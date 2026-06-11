# Research: sources/llvm-project/llvm/include/llvm/SandboxIR/BasicBlock.h

Source group: `group-006229-45868fe3e6c1`
Grouped report: `Docs/researches/groups/group-006229-45868fe3e6c1_research.md`

## `sources/llvm-project/llvm/include/llvm/SandboxIR/BasicBlock.h`
Defines SandboxIR basic blocks and block-local instruction iteration. Important symbols are `BBIterator` (bidirectional over LLVM block iterators with context-backed wrapper lookup) and `BasicBlock`, which builds a block graph from LLVM IR, exposes parent/terminator/front/back access, and supports reverse iteration. Dependencies include LLVM `BasicBlock`, SandboxIR `Value`, `Instruction`, `Function`, and `Context`; integration role is the bridge from raw LLVM CFG structure into the SandboxIR wrapper graph. Risks/study notes: iterator equality asserts shared context, iterator dereference depends on context tables containing matching instruction wrappers, and block construction eagerly materializes contained IR.
