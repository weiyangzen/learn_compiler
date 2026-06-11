# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineLICM.h

Source group: `group-006176-5512f4f27b7d`
Grouped report: `Docs/researches/groups/group-006176-5512f4f27b7d_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineLICM.h`
- Purpose: declares new-pass-manager machine LICM pass types for pre-regalloc and post-regalloc hoisting.
- Important symbols: `MachineLICMBasePass<DerivedT, PreRegAlloc>` provides `run`; `EarlyMachineLICMPass` fixes `PreRegAlloc=true`; `MachineLICMPass` fixes `false`; extern template declarations avoid redundant instantiation.
- Dependencies: only `MachinePassManager.h` is included here; implementation and analyses live elsewhere.
- Integration role: this is a thin public pass interface for pipeline construction.
- Risks: behavior differences are encoded only by the `PreRegAlloc` template boolean here, so actual semantics must be studied in the implementation before changing pass ordering.
- Study notes: read with `MachineLoopInfo.h`, dominator info, and memory/register side-effect machinery to understand hoist legality.
