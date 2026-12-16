<script lang="ts">
	import { onMount } from 'svelte';
	import { goto } from '$app/navigation';
	import { resolve } from '$app/paths';
	import BaseButton from '$lib/components/interactables/BaseButton.svelte';

	let search = $state('');

	// Jump-to links
	const sections = [
		{ id: 'quick-start', label: 'Quick Start' },
		{ id: 'how-it-works', label: 'How It Works' },
		{ id: 'reading-results', label: 'Reading Results' },
		{ id: 'pathways', label: 'Pathways' },
		{ id: 'input-guide', label: 'Input Guide' },
		{ id: 'safety-tips', label: 'Safety & Tips' },
		{ id: 'faq', label: 'FAQ' },
		{ id: 'glossary', label: 'Glossary' },
		{ id: 'troubleshooting', label: 'Troubleshooting' },
		{ id: 'references', label: 'References' }
	];

	// Quick start: how the app flows
	const steps = [
		{
			title: 'Photo & CV Check (Step 1)',
			body: 'Open Recommend, upload or take a photo and optionally run "Analyze Photo (YOLO)" to detect coffee grounds, check for contamination/materials, and preview a photo classification (Wet SCG, Dry SCG, or Mold)—or click "Skip the photo and enter details manually".'
		},
		{
			title: 'Fill in Batch Details (Step 2)',
			body: 'Choose an Intended Application (or "Explore All Applications"), set Coffee Blend, Brewing Cycle, Brewing Method, Ground Size, Moisture Condition, SCG Amount (grams), Storage Duration, Processing State, Drying Condition, and Composting Status, then tick Visible Contamination and optional Materials Mixed in / Available Equipment.'
		},
		{
			title: 'Review Results & Charts (Step 3)',
			body: 'Click "Get Recommendation" to evaluate your batch. Scroll down to view the suitability share and tier breakdown charts along with cards showing scores, predicted values, preparation guides, supporting/limiting factors, and remediation tips.'
		},
		{
			title: 'Save or Manage in History',
			body: 'Add an optional note and click "Save Recommendation" to store the batch and photo in your account history. If you navigate away unsaved, a popup lets you save & leave, stay, or leave without saving.'
		}
	];

	// How recommendations work
	const howItWorks = [
		{
			title: 'Step 1: Photo check & CV analysis (optional)',
			body: 'If you upload a photo, you can run CV analysis (/api/cv/analyze) to detect spent coffee grounds, check for mold or foreign materials, pre-fill matching options, and show a photo classification (Wet SCG, Dry SCG, or Mold)—or skip straight to manual entry.'
		},
		{
			title: 'Step 2: Server evaluation & rule scoring',
			body: 'Submitting the form sends your batch details and CV detections to the server (?/evaluate), which calculates a suitability score (0–100%), suitability tier, predicted metric, preparation guide, supporting/limiting factors, and remediation tips for each pathway.'
		},
		{
			title: 'Step 3: Pathway ranking & comparison',
			body: 'Pathways are evaluated and displayed with share and tier breakdown charts. If you pick a specific Intended Application (such as Compost & Soil Amendment, Adsorbent Applications, or Gardening), it is highlighted while other pathways remain visible for comparison.'
		}
	];

	const tiers = [
		{ name: 'High', range: '75% and above', cls: 'bg-[#34593f] text-cream' },
		{ name: 'Moderate', range: '45% to 74%', cls: 'bg-[#8a6229] text-cream' },
		{ name: 'Low', range: 'Below 45%', cls: 'bg-[#6e2b25] text-cream' }
	];

	// Reading results
	const resultParts = [
		{
			term: 'SCG Classification Badge',
			def: 'Shows the evaluated SCG state (Wet SCG, Dry SCG, or Mold), confidence percentage, and source (Photo model, Estimated from details, or Photo + details) when available.'
		},
		{
			term: 'Application Suitability Share',
			def: 'The left donut chart showing how each pathway\'s score compares across evaluated pathways, with "Top Score" in the center.'
		},
		{
			term: 'Suitability Breakdown',
			def: 'The right donut chart showing how many pathways fall into High (≥75%), Moderate (45–74%), and Low (<45%), plus "Avg Fit" in the center.'
		},
		{
			term: 'Predicted Metric & Rule Tag',
			def: 'Displays the pathway\'s predicted value and label, along with its rule code when provided by the evaluation engine.'
		},
		{
			term: 'Preparation & Ratio Guide',
			def: 'Provides suggested handling, mixing, or preparation guidance for that pathway.'
		},
		{
			term: '✓ and ✕ Factors',
			def: 'Green ✓ lines highlight supporting factors for the pathway; red ✕ lines highlight limiting factors.'
		},
		{
			term: 'How to Improve Suitability',
			def: 'Appears when remediation guidance is available, such as drying, composting, or adjusting preparation based on your inputs and equipment.'
		},
		{
			term: 'Your Intended Application & Top Match',
			def: 'Highlights your chosen Intended Application and tags the highest-scoring pathway as "Top Recommended Match" when exploring or comparing.'
		}
	];

	// Current application pathways
	const pathways = [
		{
			name: 'Compost & Soil Amendment',
			predicts: 'Suitability score & pathway metric from batch inputs',
			best: 'Clean, properly processed/composted grounds without mold or unwanted foreign materials.',
			avoid: 'Moldy grounds, unaddressed contaminants, or unsuited moisture/processing states.'
		},
		{
			name: 'Adsorbent Applications',
			predicts: 'Suitability score & pathway metric from batch inputs',
			best: 'Properly dried, contaminant-free grounds suited to sorption/adsorption use.',
			avoid: 'Excessive moisture, mold, or foreign debris that reduce sorption effectiveness.'
		},
		{
			name: 'Gardening',
			predicts: 'Suitability score & pathway metric from batch inputs',
			best: 'Safe, clean grounds paired with appropriate processing/composting and soil/amendment practices.',
			avoid: 'Moldy grounds, foreign materials, or applying unsuitable raw grounds directly without proper prep.'
		}
	];

	// Input guide
	const inputGuide = [
		{
			field: 'Photo & Analyze Photo (YOLO)',
			help: 'Optional image upload (up to 10 MB) on Step 1. Running "Analyze Photo (YOLO)" calls /api/cv/analyze to check for coffee grounds, detect mold or foreign materials, pre-fill matching checkboxes, and display a photo classification.'
		},
		{
			field: 'Intended Application',
			help: 'Choose "Explore All Applications" or pick a specific target goal ("Compost & Soil Amendment", "Adsorbent Applications", or "Gardening") to highlight it in the results.'
		},
		{
			field: 'Coffee Blend, Brewing Cycle & Brewing Method',
			help: 'Select the blend (Arabica, Robusta, Mixed, Unknown), brewing count (1 Time up to More than 4 times), and method (Espresso, Drip, French Press, Pour Over, Not Indicated).'
		},
		{
			field: 'Ground Size & Moisture Condition',
			help: 'Select Ground Size (Fine, Medium, Coarse, Unsure) and Moisture Condition (Wet, Damp, Slightly Moist, Dry).'
		},
		{
			field: 'SCG Amount (grams)',
			help: 'Required and must be greater than 0. Enter a positive numeric weight (e.g., 250) to enable "Get Recommendation".'
		},
		{
			field: 'Storage Duration, Processing State, Drying Condition & Composting Status',
			help: 'Indicate how the batch has been stored and treated (e.g., Freshly Collected to Stored for longer; Raw, Dried, Composted, Thermally Processed; Not Dried, Air-Dried, Oven-Dried; Not Composted to Fully Composted).'
		},
		{
			field: 'Visible Contamination (required)',
			help: 'Select at least one option: No Contamination, Mold, Foreign Materials, or Unsure. Selecting "No Contamination" clears other options, and selecting another option clears "No Contamination".'
		},
		{
			field: 'Materials Mixed in & Available Equipment',
			help: 'Optional checkboxes for materials (Soil, Peat Moss, Manure, Paper Pulp, Sawdust) and equipment (Oven, Grinder, Blender).'
		}
	];

	// Safety & tips
	const safety = [
		{
			title: 'Discard visibly moldy SCG',
			body: 'Mold is a contamination hazard and degrades suitability. Do not use moldy grounds for soil, gardening, or adsorbent reuse.'
		},
		{
			title: 'Remove foreign materials',
			body: 'Separate filters, packaging, debris, or non-coffee items before reusing or saving batch records.'
		},
		{
			title: 'Follow safe drying & equipment practices',
			body: 'Take care when using an oven, grinder, or blender, avoid fine dust inhalation, and never leave heating appliances unattended.'
		},
		{
			title: 'Store and handle batches promptly',
			body: 'Moist SCG spoils quickly—dry grounds or process them promptly rather than leaving wet batches sitting.'
		},
		{
			title: 'Verify CV pre-fills before submitting',
			body: 'Photo analysis pre-fills checkboxes when available, so always review the selected contamination and material options before clicking "Get Recommendation".'
		},
		{
			title: 'Save important evaluations',
			body: 'Unsaved recommendations are lost if you reset or leave the page without saving.'
		}
	];

	const glossary = [
		{ term: 'SCG', def: 'Spent coffee grounds remaining after brewing.' },
		{ term: 'CV Analysis (/api/cv/analyze)', def: 'Optional computer-vision check that inspects an uploaded photo for coffee grounds, contamination/materials, and moisture/mold classification.' },
		{ term: 'SCG Classification', def: 'The resulting state label (Wet SCG, Dry SCG, or Mold) shown with a confidence score and source indicator.' },
		{ term: 'Suitability Score (0–100%)', def: 'The calculated fit score for an application pathway based on your submitted batch details and CV detections.' },
		{ term: 'Suitability Level', def: 'Tier label for a score: High (75% and above), Moderate (45% to 74%), or Low (below 45%).' },
		{ term: 'Intended Application', def: 'The specific reuse pathway you select on the form to highlight in the results, or "Explore All Applications" to compare all pathways.' },
		{ term: 'Supporting / Limiting Factors', def: 'The ✓ items that strengthen a pathway score and ✕ items that lower it.' },
		{ term: 'Remediation', def: 'Suggested adjustments ("How to Improve Suitability") to improve a pathway\'s fit.' },
		{ term: 'Adsorbent Application', def: 'Using treated/dried SCG to adsorb moisture or substances from air or liquids.' },
		{ term: 'Compost & Soil Amendment', def: 'Reusing SCG as part of composting or soil conditioning to support organic matter and plant growth.' }
	];

	const faqs = [
		{
			q: 'Why is the Get Recommendation button disabled?',
			a: 'SCG Amount (grams) must be greater than 0 and at least one Visible Contamination checkbox must be selected (and evaluation cannot currently be in progress).'
		},
		{
			q: 'What does "Explore All Applications" do vs. picking a specific application?',
			a: '"Explore All Applications" compares all evaluated pathways without pinning one as your target goal. Selecting a specific application highlights that pathway in the results while still showing the other pathways.'
		},
		{
			q: 'Can I continue without uploading or verifying a photo?',
			a: 'Yes. On Step 1 you can click "Skip the photo and enter details manually" to go straight to the form.'
		},
		{
			q: 'What does "Analyze Photo (YOLO)" do?',
			a: 'When available, it analyzes your photo to verify coffee grounds, detect mold or foreign materials, pre-fill matching checkboxes, and display a photo classification badge and confidence score.'
		},
		{
			q: 'Why does "No Contamination" uncheck other contamination options (and vice versa)?',
			a: '"No Contamination" is mutually exclusive with Mold, Foreign Materials, and Unsure, so selecting it clears the others and selecting any specific option clears "No Contamination".'
		},
		{
			q: 'Are the recommendations lab-certified results?',
			a: 'No. As noted at the top of the Help page, recommendations are prototype estimates for educational use and are not lab-validated.'
		},
		{
			q: 'What happens if I try to leave with an unsaved recommendation?',
			a: 'A confirmation modal asks whether you want to "Leave without saving", "Stay", or "Save & leave".'
		},
		{
			q: 'Where are saved recommendations stored and how do I update one?',
			a: 'Saved recommendations (along with your photo and optional note) are stored in your account history. To change inputs and get new results, run a new evaluation and save it.'
		}
	];

	const troubleshooting = [
		{
			issue: 'Get Recommendation stays disabled',
			fix: 'Make sure SCG Amount (grams) is above 0 and at least one Visible Contamination box (such as "No Contamination") is checked.'
		},
		{
			issue: 'Photo won\'t continue or shows an invalid photo message',
			fix: 'Ensure the file is an image under 10 MB, retry photo analysis if needed, or click "Skip the photo and enter details manually".'
		},
		{
			issue: 'Page doesn\'t automatically jump to results',
			fix: 'Scroll down below the form to "Assessment & Application Recommendations" (#results-section).'
		},
		{
			issue: 'Leave-without-saving popup keeps appearing',
			fix: 'You have generated results that have not been saved yet. Click "Save & leave" or "Leave without saving" to navigate away.'
		},
		{
			issue: 'Scores or classifications look unexpected',
			fix: 'Review Moisture Condition, Processing State, Drying Condition, Composting Status, and Visible Contamination, then click "Get Recommendation" again to re-evaluate.'
		}
	];

	const references = [
		'KafeIn Recommend & Evaluation Workflow (SvelteKit application documentation & pathway rules)',
		'Published literature on spent coffee grounds (SCG) reuse in composting, soil/gardening amendments, and adsorption applications'
	];

	const q = $derived(search.trim().toLowerCase());
	const match = (...parts: string[]) => !q || parts.some((p) => p.toLowerCase().includes(q));

	const filteredFaqs = $derived(faqs.filter((f) => match(f.q, f.a)));
	const filteredGlossary = $derived(glossary.filter((g) => match(g.term, g.def)));
	const filteredPathways = $derived(
		pathways.filter((p) => match(p.name, p.predicts, p.best, p.avoid))
	);
	const filteredInputs = $derived(inputGuide.filter((i) => match(i.field, i.help)));
	const filteredSafety = $derived(safety.filter((s) => match(s.title, s.body)));
	const filteredTroubleshooting = $derived(
		troubleshooting.filter((t) => match(t.issue, t.fix))
	);

	const noResults = $derived(
		!!q &&
			filteredFaqs.length === 0 &&
			filteredGlossary.length === 0 &&
			filteredPathways.length === 0 &&
			filteredInputs.length === 0 &&
			filteredSafety.length === 0 &&
			filteredTroubleshooting.length === 0
	);

	let previousOpenStates = new Map<HTMLDetailsElement, boolean>();

	function expandAllForPrint() {
		previousOpenStates.clear();
		document.querySelectorAll<HTMLDetailsElement>('.help-print-root details').forEach((el) => {
			previousOpenStates.set(el, el.open);
			el.open = true;
		});
	}

	function restoreAfterPrint() {
		previousOpenStates.forEach((wasOpen, el) => {
			el.open = wasOpen;
		});
		previousOpenStates.clear();
	}

	onMount(() => {
		const mediaQuery = window.matchMedia('print');
		const handleChange = (e: MediaQueryListEvent) => {
			if (e.matches) {
				expandAllForPrint();
			} else {
				restoreAfterPrint();
			}
		};

		window.addEventListener('beforeprint', expandAllForPrint);
		window.addEventListener('afterprint', restoreAfterPrint);
		mediaQuery.addEventListener('change', handleChange);

		return () => {
			window.removeEventListener('beforeprint', expandAllForPrint);
			window.removeEventListener('afterprint', restoreAfterPrint);
			mediaQuery.removeEventListener('change', handleChange);
		};
	});

	function handlePrint() {
		expandAllForPrint();
		window.print();
		// Fallback cleanup in case afterprint isn't fired in a headless/embedded viewer
		setTimeout(restoreAfterPrint, 500);
	}
</script>

<div class="help-print-root mx-auto w-full max-w-5xl p-8 text-milk">
	<div class="mb-6 flex flex-col gap-3 sm:flex-row sm:items-start sm:justify-between">
		<div>
			<h1 class="mb-1 text-3xl font-semibold">Help</h1>
			<p class="text-cream">
				Guides, definitions and troubleshooting for getting SCG reuse recommendations.
			</p>
		</div>
		<div class="shrink-0 print:hidden">
			<BaseButton palette="caramel" onclick={handlePrint}>Print Guide</BaseButton>
		</div>
	</div>

	<!-- Disclaimer -->
	<div class="mb-6 rounded-md border border-caramel/40 bg-caramel/10 p-3 text-sm text-cream">
		<strong class="text-caramel">Note:</strong> Recommendations are prototype estimates for educational
		use and are not lab-validated. Always follow proper safety practices.
	</div>

	<input
		type="text"
		bind:value={search}
		placeholder="Search help topics..."
		class="mb-4 block w-full rounded-md border border-espresso bg-cream px-3 py-2 text-ground placeholder-mocha focus:border-caramel focus:ring-1 focus:ring-caramel focus:outline-none print:hidden"
	/>

	<!-- Jump to -->
	{#if !q}
		<nav class="mb-6 flex flex-wrap gap-2 print:hidden" aria-label="Jump to section">
			{#each sections as s (s.id)}
				<a
					href="#{s.id}"
					class="rounded-full border border-milk/20 bg-espresso/50 px-3 py-1 text-sm text-cream hover:border-caramel hover:text-caramel"
				>
					{s.label}
				</a>
			{/each}
		</nav>
	{/if}

	{#if noResults}
		<p class="mb-6 text-sm text-milk/60 italic">No help topics match your search.</p>
	{/if}

	{#if !q}
		<!-- Quick start -->
		<section id="quick-start" class="mb-6 scroll-mt-6 rounded-lg border border-milk/20 bg-espresso/50 p-5">
			<h2 class="mb-4 text-2xl font-semibold text-caramel">Quick Start</h2>
			<ol class="grid grid-cols-1 gap-4 md:grid-cols-2">
				{#each steps as step, i (step.title)}
					<li class="rounded-md bg-ground/50 p-4">
						<p class="mb-1 font-semibold">
							<span class="mr-2 inline-flex h-6 w-6 items-center justify-center rounded-full bg-caramel text-sm text-espresso">{i + 1}</span>{step.title}
						</p>
						<p class="text-sm text-milk/75">{step.body}</p>
					</li>
				{/each}
			</ol>
			<div class="mt-4 flex flex-wrap gap-3 print:hidden">
				<BaseButton palette="matcha" onclick={() => goto(resolve('/(app)/recommend'))}>New Recommendation</BaseButton>
				<BaseButton palette="navy" onclick={() => goto(resolve('/(app)/history'))}>View History</BaseButton>
			</div>
		</section>

		<!-- How recommendations work -->
		<section id="how-it-works" class="mb-6 scroll-mt-6 rounded-lg border border-milk/20 bg-espresso/50 p-5">
			<h2 class="mb-4 text-2xl font-semibold text-caramel">How Recommendations Work</h2>
			<div class="grid grid-cols-1 gap-3 md:grid-cols-3">
				{#each howItWorks as h (h.title)}
					<div class="rounded-md bg-ground/50 p-4">
						<p class="mb-1 font-semibold text-caramel">{h.title}</p>
						<p class="text-sm text-milk/75">{h.body}</p>
					</div>
				{/each}
			</div>
			<p class="mt-4 text-xs text-cream/70">
				Current evaluated pathways: Compost &amp; Soil Amendment, Adsorbent Applications, and Gardening.
			</p>
			<h3 class="mt-4 mb-2 font-semibold">Suitability levels</h3>
			<div class="grid grid-cols-1 gap-3 sm:grid-cols-3">
				{#each tiers as t (t.name)}
					<div class="rounded-md bg-ground/50 p-3">
						<span class="mb-1 inline-block rounded-lg px-3 py-1 text-sm font-bold {t.cls}">{t.name}</span>
						<p class="text-sm text-milk/75">{t.range}</p>
					</div>
				{/each}
			</div>
		</section>

		<!-- Reading results -->
		<section id="reading-results" class="mb-6 scroll-mt-6 rounded-lg border border-milk/20 bg-espresso/50 p-5">
			<h2 class="mb-4 text-2xl font-semibold text-caramel">Reading Your Results</h2>
			<dl class="grid grid-cols-1 gap-3 md:grid-cols-2">
				{#each resultParts as r (r.term)}
					<div class="rounded-md bg-ground/50 p-3">
						<dt class="font-semibold text-caramel">{r.term}</dt>
						<dd class="text-sm text-milk/75">{r.def}</dd>
					</div>
				{/each}
			</dl>
		</section>
	{/if}

	<!-- Pathways -->
	{#if filteredPathways.length > 0}
		<section id="pathways" class="mb-6 scroll-mt-6 rounded-lg border border-milk/20 bg-espresso/50 p-5">
			<h2 class="mb-4 text-2xl font-semibold text-caramel">Application Pathways</h2>
			<div class="grid grid-cols-1 gap-3 md:grid-cols-2">
				{#each filteredPathways as p (p.name)}
					<div class="rounded-md bg-ground/50 p-4">
						<p class="font-semibold text-caramel">{p.name}</p>
						<p class="mt-1 text-xs text-milk/60">Evaluates: {p.predicts}</p>
						<p class="mt-2 text-sm text-[#9be0af]">✓ {p.best}</p>
						<p class="mt-1 text-sm text-[#f29b94]">✕ {p.avoid}</p>
					</div>
				{/each}
			</div>
		</section>
	{/if}

	<!-- Input guide -->
	{#if filteredInputs.length > 0}
		<section id="input-guide" class="mb-6 scroll-mt-6 rounded-lg border border-milk/20 bg-espresso/50 p-5">
			<h2 class="mb-4 text-2xl font-semibold text-caramel">Input Guide</h2>
			<dl class="space-y-3">
				{#each filteredInputs as i (i.field)}
					<div class="rounded-md border-l-4 border-caramel bg-ground/50 p-3">
						<dt class="font-semibold">{i.field}</dt>
						<dd class="text-sm text-milk/75">{i.help}</dd>
					</div>
				{/each}
			</dl>
		</section>
	{/if}

	<!-- Safety & tips -->
	{#if filteredSafety.length > 0}
		<section id="safety-tips" class="mb-6 scroll-mt-6 rounded-lg border border-milk/20 bg-espresso/50 p-5">
			<h2 class="mb-4 text-2xl font-semibold text-caramel">Safety Notes & Tips</h2>
			<div class="grid grid-cols-1 gap-3 md:grid-cols-2">
				{#each filteredSafety as s (s.title)}
					<div class="rounded-md bg-ground/50 p-3">
						<p class="font-semibold">{s.title}</p>
						<p class="text-sm text-milk/75">{s.body}</p>
					</div>
				{/each}
			</div>
		</section>
	{/if}

	<!-- FAQ -->
	{#if !q || filteredFaqs.length > 0}
		<section id="faq" class="mb-6 scroll-mt-6 rounded-lg border border-milk/20 bg-espresso/50 p-5">
			<h2 class="mb-4 text-2xl font-semibold text-caramel">Frequently Asked Questions</h2>
			<div class="space-y-2">
				{#each filteredFaqs as faq (faq.q)}
					<details class="group rounded-md bg-ground/50 p-3">
						<summary class="cursor-pointer font-semibold marker:text-caramel">{faq.q}</summary>
						<p class="mt-2 text-sm text-milk/75">{faq.a}</p>
					</details>
				{/each}
			</div>
		</section>
	{/if}

	<!-- Glossary -->
	{#if !q || filteredGlossary.length > 0}
		<section id="glossary" class="mb-6 scroll-mt-6 rounded-lg border border-milk/20 bg-espresso/50 p-5">
			<h2 class="mb-4 text-2xl font-semibold text-caramel">Glossary</h2>
			<dl class="grid grid-cols-1 gap-3 md:grid-cols-2">
				{#each filteredGlossary as g (g.term)}
					<div class="rounded-md bg-ground/50 p-3">
						<dt class="font-semibold text-caramel">{g.term}</dt>
						<dd class="text-sm text-milk/75">{g.def}</dd>
					</div>
				{/each}
			</dl>
		</section>
	{/if}

	<!-- Troubleshooting -->
	{#if filteredTroubleshooting.length > 0}
		<section id="troubleshooting" class="mb-6 scroll-mt-6 rounded-lg border border-milk/20 bg-espresso/50 p-5">
			<h2 class="mb-4 text-2xl font-semibold text-caramel">Troubleshooting</h2>
			<div class="space-y-3">
				{#each filteredTroubleshooting as t (t.issue)}
					<div class="rounded-md border-l-4 border-caramel bg-ground/50 p-3">
						<p class="font-semibold">{t.issue}</p>
						<p class="text-sm text-milk/75">{t.fix}</p>
					</div>
				{/each}
			</div>
		</section>
	{/if}

	<!-- References -->
	{#if !q}
		<section id="references" class="scroll-mt-6 rounded-lg border border-milk/20 bg-espresso/50 p-5">
			<h2 class="mb-4 text-2xl font-semibold text-caramel">References</h2>
			<p class="mb-3 text-sm text-milk/75">
				Scoring rules, pathway guidance, and reuse concepts reflect:
			</p>
			<ul class="list-disc space-y-1 pl-5 text-sm text-milk/75 marker:text-caramel">
				{#each references as r (r)}
					<li>{r}</li>
				{/each}
			</ul>
		</section>
	{/if}
</div>

<style>
	@media print {
		:global(body) {
			background: #ffffff !important;
			color: #18181b !important;
			-webkit-print-color-adjust: exact;
			print-color-adjust: exact;
		}

		.help-print-root {
			max-width: 100% !important;
			padding: 0.25in !important;
			color: #18181b !important;
			font-size: 10.5pt;
			line-height: 1.45;
		}

		.help-print-root section {
			background: #ffffff !important;
			border: 1px solid #d4d4d8 !important;
			padding: 1rem !important;
			margin-bottom: 1rem !important;
			border-radius: 6px !important;
		}

		.help-print-root h1,
		.help-print-root h2,
		.help-print-root h3,
		.help-print-root dt,
		.help-print-root summary {
			color: #18181b !important;
			break-after: avoid;
			page-break-after: avoid;
		}

		.help-print-root p,
		.help-print-root dd,
		.help-print-root li {
			color: #27272a !important;
		}

		.help-print-root .text-cream,
		.help-print-root .text-milk,
		.help-print-root .text-milk\/75,
		.help-print-root .text-milk\/60,
		.help-print-root .text-caramel {
			color: #18181b !important;
		}

		.help-print-root [class*='bg-ground'],
		.help-print-root [class*='bg-espresso'],
		.help-print-root [class*='bg-caramel'] {
			background: #f8fafc !important;
			border-color: #cbd5e1 !important;
		}

		.help-print-root li,
		.help-print-root dl > div,
		.help-print-root details,
		.help-print-root .grid > div {
			break-inside: avoid;
			page-break-inside: avoid;
		}

		.help-print-root .grid {
			grid-template-columns: 1fr !important;
			gap: 0.6rem !important;
		}

		.help-print-root details > p {
			display: block !important;
			padding-left: 0.5rem;
			border-left: 2px solid #cbd5e1;
		}
	}
</style>