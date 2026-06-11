# Research: sources/llvm-project/llvm/include/llvm/Analysis/InlineCost.h

Source group: `group-006159-3db8503101fc`
Grouped report: `Docs/researches/groups/group-006159-3db8503101fc_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/InlineCost.h`
- Purpose: public API for LLVM’s inlining cost model and related pass plumbing. It exposes thresholds, result types, parameterization, and entry points used by the inliner and diagnostics.
- Important symbols: `InlineConstants` threshold/penalty constants; `CostBenefitPair`; `InlineCost` with sentinel `AlwaysInlineCost`/`NeverInlineCost`; `InlineResult`; `InlineParams`; APIs such as `getInlineParams*`, `getInlineCost`, `getAttributeBasedInliningDecision`, `getInliningCostEstimate`, `getInliningCostFeatures`, `isInlineViable`.
- Dependencies: ties together IR (`CallBase`, `Function`), target hooks (`TargetTransformInfo`, `TargetLibraryInfo`), profiling (`BlockFrequencyInfo`, `ProfileSummaryInfo`), assumptions, ephemeral values, and remark emission.
- Integration role: central contract between inline heuristics/ML feature extraction and the pass pipeline; both new-PM pass `InlineCostAnnotationPrinterPass` and core inliner code consume it.
- Risks: `InlineCost` accessors assert on always/never sentinel states; `operator bool()` means “cost < threshold”, not mere validity; heavy APIs are explicitly expensive; thresholds are partly dynamic and caller-sensitive.
- Study notes: distinguish legality (`isInlineViable`, attribute-based decisions) from profitability (`getInlineCost`); note attribute names for per-function tuning and stack-size constraints.
