# Research: sources/llvm-project/llvm/lib/CodeGen/BasicBlockPathCloning.cpp

Source group: `group-006274-0eeea2220f69`
Grouped report: `Docs/researches/groups/group-006274-0eeea2220f69_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/BasicBlockPathCloning.cpp`
- **Purpose:** Applies machine-level path cloning for `-fbasic-block-sections=list`, creating cloned basic blocks with distinct `CloneID`s so later basic-block section clustering can refer to cloned path instances.
- **Core structures:** `CloneMachineBasicBlock` duplicates instructions, successors, and explicit fallthrough branches while assigning a new `UniqueBBID{BaseID, CloneID}`. `IsValidCloning` enforces path legality; `ApplyCloning` performs the CFG rewiring.
- **Validation rules:** Every BBID in a requested path must resolve to an existing block; consecutive IDs must already be in successor relation; non-tail blocks cannot end in indirect branches; path blocks cannot contain non-duplicable non-CFI instructions, have their machine block address taken, or be `asm goto` indirect targets.
- **Integration/dependencies:** Uses clone paths from `BasicBlockSectionsProfileReaderWrapperPass`, requires target branch duplication helpers from `TargetInstrInfo`, and is only meaningful when BB sections mode is `BasicBlockSection::List`. It also aborts on `hasInstrProfHashMismatch(MF)`.
- **Behavioral edges/risks:** The first block of a clone path is not cloned, only rewired. When a path is rejected, clone counters are still incremented so cluster-to-clone numbering stays aligned with profile expectations; that preserves mapping stability but means requested clone IDs can be “burned” without materialized blocks.
- **Study notes:** The critical detail is CFG rewiring through `PrevBB->ReplaceUsesOfBlockWith(OrigBB, CloneBB)`: the pass does not rebuild paths globally, it incrementally peels a cloned suffix off the original path. The explicit fallthrough insertion is there to make later section reordering safe.
