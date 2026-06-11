# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIAnnotateControlFlow.cpp

Source group: `group-006454-a85864afe46f`
Grouped report: `Docs/researches/groups/group-006454-a85864afe46f_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIAnnotateControlFlow.cpp`
Purpose: GCN/SI-era IR pass that inserts `amdgcn_if`, `amdgcn_else`, `amdgcn_if_break`, `amdgcn_loop`, and `amdgcn_end_cf` intrinsics to annotate structured divergent control flow. Important symbols: `SIAnnotateControlFlow`, control-flow stack of `(BasicBlock*, saved-exec-mask)`, uniformity checks via `UniformityInfo`, loop handling in `handleLoopCondition` / `handleLoop`, and stack-based closure in `closeControlFlow`; it depends on structurized CFG, dominators, loop info, and AMDGPU intrinsics. Integration/risk: both new-PM and legacy wrappers are present; the pass hard-fails if CFG is not properly structured, and it mutates CFG with edge/block splitting to make exec-mask values dominate uses.
