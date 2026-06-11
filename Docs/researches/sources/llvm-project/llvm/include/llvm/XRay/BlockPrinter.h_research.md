# Research: sources/llvm-project/llvm/include/llvm/XRay/BlockPrinter.h

Source group: `group-006248-10661c8c3b9e`
Grouped report: `Docs/researches/groups/group-006248-10661c8c3b9e_research.md`

## `sources/llvm-project/llvm/include/llvm/XRay/BlockPrinter.h`
- Purpose: `RecordVisitor` that pretty-prints one FDR block in a human-oriented format.
- Important symbols: `BlockPrinter`, internal `State` enum, `reset`, visitor overloads.
- Dependencies/config: uses `raw_ostream`, `RecordPrinter`, and FDR record types.
- Integration role: presentation layer after record grouping/verification.
- Risks: formatting behavior is stateful; callers should `reset()` between blocks to avoid cross-block formatting errors.
- Study notes: state machine distinguishes preamble/metadata/function/arg/custom-event phases, implying output format depends on legal record ordering.
