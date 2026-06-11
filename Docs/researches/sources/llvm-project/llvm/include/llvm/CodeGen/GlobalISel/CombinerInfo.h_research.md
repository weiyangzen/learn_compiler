# Research: sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/CombinerInfo.h

Source group: `group-006170-a005512941d0`
Grouped report: `Docs/researches/groups/group-006170-a005512941d0_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/CombinerInfo.h`
- Purpose: configuration object controlling GlobalISel combiner legality policy, optimization mode, iteration limits, and observer behavior.
- Important symbols: flags for `IllegalOpsAllowed`, `LegalizeIllegalOps`, `EnableOpt`, `EnableOptSize`, `EnableMinSize`, `MaxIterations`; `ObserverLevel` chooses between `Basic`, `DCE`, and `SinglePass`; `EnableFullDCE` gates initial full dead-code elimination.
- Dependencies/integration: optionally references `LegalizerInfo`; consumed by `Combiner`/`CombinerHelper`.
- Risks/study notes: constructor asserts legalizer info exists when needed; observer/iteration knobs are core compile-time vs completeness controls.
