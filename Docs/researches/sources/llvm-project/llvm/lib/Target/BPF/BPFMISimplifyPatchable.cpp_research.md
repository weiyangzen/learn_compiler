# Research: sources/llvm-project/llvm/lib/Target/BPF/BPFMISimplifyPatchable.cpp

Source group: `group-006494-f88cd6d60e69`
Grouped report: `Docs/researches/groups/group-006494-f88cd6d60e69_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BPFMISimplifyPatchable.cpp`
Implements a pre-emit pass that simplifies patchable CORE-related instruction patterns. It targets `LD_imm64` of special globals representing abstract member access or BTF type ID, then removes intermediate loads and propagates the relocation-bearing register into downstream uses; when possible it folds dependent `ADD_rr` plus load/store/shift users into dedicated `CORE_LD64`, `CORE_LD32`, `CORE_ST`, or `CORE_SHIFT` pseudos. Key controls are `DisableCOREOptimization`, AMA/type-id attribute checks, and the `SkipInsts` set used to avoid double-processing. The logic is pattern-heavy and sensitive to exact MI shapes, so it is a likely maintenance hotspot if upstream CORE IR/MI formation changes.
