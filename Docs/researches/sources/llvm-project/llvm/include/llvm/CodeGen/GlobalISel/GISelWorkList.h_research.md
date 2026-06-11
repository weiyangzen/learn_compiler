# Research: sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/GISelWorkList.h

Source group: `group-006171-92f6434b9da3`
Grouped report: `Docs/researches/groups/group-006171-92f6434b9da3_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/GISelWorkList.h`
- Purpose: lightweight worklist for `MachineInstr *` with stable indices and cheap removals.
- Important symbols/configuration: template `GISelWorkList<N>` stores `SmallVector<MachineInstr *, N>` plus `DenseMap<MachineInstr *, unsigned>`; supports `deferred_insert`, `finalize`, `insert`, `remove`, `pop_back_val`, `clear`.
- Dependencies: only depends on LLVM ADT containers and forward-declared `MachineInstr`.
- Integration role: utility for iterative GISel passes that need deduplicated scheduling without `SetVector`’s element-shifting costs.
- Risks: `deferred_insert` bypasses duplicate checks until `finalize`; using the worklist before finalization is guarded only by ABI-breaking asserts. `pop_back_val` skips null tombstones but assumes the logical worklist is non-empty.
- Study notes: the central design choice is tombstoning removed entries in the vector while keeping membership in the map authoritative.
