# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineSizeOpts.h

Source group: `group-006177-07a027578930`
Grouped report: `Docs/researches/groups/group-006177-07a027578930_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineSizeOpts.h`
- Purpose: shared machine-IR helpers for profile-guided size optimization decisions.
- Important symbols: three `shouldOptimizeForSize` overloads for `MachineFunction` and `MachineBasicBlock`, with either `MachineBlockFrequencyInfo` or `MBFIWrapper`, plus `PGSOQueryType`.
- Dependencies: `ProfileSummaryInfo`, machine block/function types, `SizeOpts.h`.
- Integration role: gives machine passes a uniform predicate for size-oriented heuristics driven by profile summaries/frequencies.
- Risks: decision quality depends on correct PSI/MBFI availability and on caller choosing the right `PGSOQueryType`.
- Study notes: this is policy query glue, not a pass; look for callers to see how machine optimizations gate on PGO size hints.
