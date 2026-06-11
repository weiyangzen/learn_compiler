# Research: sources/llvm-project/clang/test/CIR/CodeGen/atomic-thread-fence.c

Source group: `group-005052-e6f12259ac37`
Grouped report: `Docs/researches/groups/group-005052-e6f12259ac37_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/atomic-thread-fence.c`
- Purpose: verifies thread-fence and signal-fence lowering for constant and variable memory orders, plus interaction with nearby atomic loads/stores.
- Key symbols: `applyThreadFence`, `applySignalFence`, `modifyWith*Fence`, `loadWith*Fence`, `const_*fence`, `variable_*fences`, and `struct Data`.
- Configuration: CIR is checked on AArch64 for fence ops; LLVM/classic LLVM are checked on x86_64 for resulting `fence` instructions and control-flow expansion.
- Integration role: covers both fixed-order mapping (`consume` treated as `acquire`, `relaxed` omitted) and runtime-order lowering into `switch` blocks that conditionally emit fences.
- Risks/study notes: distinction between `syncscope(system)` and `syncscope(single_thread)` is the core semantic axis. The variable-order cases are useful to study because CIR emits explicit `cir.switch` and classic LLVM uses slightly different CFG shapes while preserving the same order-to-fence mapping.
