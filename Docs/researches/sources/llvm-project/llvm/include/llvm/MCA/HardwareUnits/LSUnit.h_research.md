# Research: sources/llvm-project/llvm/include/llvm/MCA/HardwareUnits/LSUnit.h

Source group: `group-006223-605db496d27b`
Grouped report: `Docs/researches/groups/group-006223-605db496d27b_research.md`

## `sources/llvm-project/llvm/include/llvm/MCA/HardwareUnits/LSUnit.h`
Purpose: models load/store queue capacity and memory-order dependencies, with `LSUnitBase` as abstract API and `LSUnit` as the default weak-ordering implementation. Important symbols: queue accounting (`LQSize`, `SQSize`, `Used*Entries`), readiness APIs (`isReady/isPending/isWaiting`), dispatch tokenization via `Instruction::LSUTokenID`, and nested `MemoryGroup`, which tracks predecessor counts, execution state, successor edges, and critical memory dependency data. Dependencies: `HardwareUnit`, `Instruction.h`, `MCSchedModel`, `DenseMap`, `SmallVector`. Integration role: scheduler asks LSU for availability and memory-token dispatch; retire/execute stages notify issue/execute/retire so memory groups advance correctly. Risks/study notes: the model is intentionally approximate: one queue entry per mem op, no cache/miss modeling, barrier inference via `mayLoad/mayStore` plus side effects, and alias behavior controlled by `AssumeNoAlias`; these assumptions materially affect simulated ordering and queue pressure.
