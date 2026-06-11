# Research: sources/llvm-project/llvm/include/llvm/CodeGen/LazyMachineBlockFrequencyInfo.h

Source group: `group-006173-d60274f726e3`
Grouped report: `Docs/researches/groups/group-006173-d60274f726e3_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/LazyMachineBlockFrequencyInfo.h`
- Purpose: declares a legacy machine-function analysis pass that lazily materializes `MachineBlockFrequencyInfo` only when requested.
- Important symbols: `LazyMachineBlockFrequencyInfoPass`, owned cached analyses (`OwnedMBFI`, `OwnedMLI`, `OwnedMDT`), `calculateIfNotAvailable`, and `getBFI`.
- Dependencies: `MachineBlockFrequencyInfo`, `MachineLoopInfo`, `MachineDominatorTree`, `MachineFunctionPass`.
- Integration role: compatibility/performance helper for legacy PM consumers that may not always need MBFI; it can synthesize prerequisite analyses on demand.
- Risks/invariants: caches are mutable and tied to the current `MachineFunction *MF`; callers must not assume eager computation or availability of external analysis results. The header explicitly says this should be unnecessary in the new PM.
- Study notes: useful mainly for understanding legacy analysis plumbing and on-demand fallback behavior.
