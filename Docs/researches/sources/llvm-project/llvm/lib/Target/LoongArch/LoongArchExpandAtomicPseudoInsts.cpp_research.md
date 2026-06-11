# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchExpandAtomicPseudoInsts.cpp

Source group: `group-006520-d6115f0e5cf1`
Grouped report: `Docs/researches/groups/group-006520-d6115f0e5cf1_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchExpandAtomicPseudoInsts.cpp`
Late machine pass that expands LoongArch atomic pseudos into explicit LL/SC control-flow loops. Important paths are `expandAtomicBinOp`, `expandAtomicMinMaxOp`, `expandAtomicCmpXchg`, and `expandAtomicCmpXchg128`, which create new basic blocks, build retry loops with `LL_*`/`SC_*`/`SC_Q`, handle masked 32-bit variants, and insert `DBAR` based on failure ordering and `HasLD_SEQ_SA`. Integration-wise it is placed late to preserve forward-progress assumptions for LL/SC sequences; major risks are CFG surgery complexity, width-specific assumptions, and keeping pseudo opcodes in sync with instruction selection/lowering.
