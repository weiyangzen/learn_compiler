# Research: sources/llvm-project/llvm/lib/Analysis/InlineCost.cpp

Source group: `group-006254-d320d4cfa0f0`
Grouped report: `Docs/researches/groups/group-006254-d320d4cfa0f0_research.md`

## `sources/llvm-project/llvm/lib/Analysis/InlineCost.cpp`
- Purpose: implements LLVM’s main inline-cost engine plus feature extraction for ML-style advisors, attribute-based hard decisions, viability checks, and `InlineParams` construction.
- Configuration surface is large: thresholds (`inline-threshold`, `inlinehint-threshold`, hot/cold thresholds), penalties (`inline-call-penalty`, `inline-instr-cost`, `inline-memaccess-cost`), stack-size limits, cost-benefit toggles/multipliers, `inline-all-viable-calls`, and debug/annotation controls.
- Core architecture: abstract `CallAnalyzer` walks the callee in callsite context, tracking simplifications, dead blocks, pointer base+offset reasoning, SROA opportunities, load elimination, recursion, stack growth, and uninlinable constructs. `InlineCostCallAnalyzer` adds threshold/cost accounting and cost-benefit analysis. `InlineCostFeaturesAnalyzer` emits feature vectors instead of a final cost.
- Important behavior: argument-to-parameter remapping seeds `SimplifiedValues`; the visitor folds constants, prunes dead CFG via known branch/switch outcomes, discounts callsite setup cost, models vector/single-BB/static bonuses, rejects problematic constructs (`indirectbr`, `returns_twice`, varargs init, `localescape`, recursion, oversized stack/dynamic alloca), and can stop early once cost crosses threshold.
- Public APIs: `getInlineCost`, `getInliningCostEstimate`, `getInliningCostFeatures`, `getAttributeBasedInliningDecision`, `isInlineViable`, `getInlineParams*`, and `getCallsiteCost`. These are the main interfaces consumed by advisors and inline-ordering code.
- Dependencies/integration: extremely coupled to `TTI`, `TLI`, `BFI`, `PSI`, `AssumptionCache`, `EphemeralValuesCache`, constant folding/simplify utilities, loop/dominator analyses, and ORE remarks. It is the canonical inliner heuristic implementation.
- Risks/study notes: many heuristics are layered and stateful, so subtle interactions matter more than any single threshold. The best study path is `getInlineCost` → `InlineCostCallAnalyzer::analyze` → `CallAnalyzer::analyzeBlock`/visitor methods → `finalizeAnalysis`. Watch for conservative bailouts and for thresholds being mutated by caller/callee attributes, hotness, and target hooks.
