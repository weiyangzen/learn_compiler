# Research: sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/Combiner.h

Source group: `group-006170-a005512941d0`
Grouped report: `Docs/researches/groups/group-006170-a005512941d0_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/Combiner.h`
- Purpose: base class for per-function GlobalISel combiners, typically paired with TableGen-generated matching code.
- Important symbols: owns a `GISelWorkList`, `MachineIRBuilder` or CSE-aware builder, observer wrapper, and references to `CombinerInfo`, `MachineFunction`, `MRI`, value tracking, and optional `GISelCSEInfo`; key APIs are `tryCombineAll` and `combineMachineInstrs`.
- Dependencies/integration: extends `GIMatchTableExecutor`; uses observer levels/worklist maintenance to drive iterative combining and optional DCE/CSE.
- Risks/study notes: worklist/observer behavior is central and configurable; `tryDCE` and setup state likely affect compile-time/completeness tradeoffs more than individual combines.
