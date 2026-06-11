# Research: sources/llvm-project/clang/test/CodeGen/X86/x86-atomic-double.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/x86-atomic-double.c`
Purpose: Ensure `_Atomic double` increment/decrement expressions become floating `atomicrmw` IR on x86 and x86_64. Important symbols/config: `test_double_post_inc/post_dc/pre_dc/pre_inc`, `pr107054`; generated `CHECK` blocks assert `fadd/fsub` plus post/pre result adjustment. Dependencies/integration: pure C11 atomics, target CPU `core2`; validates frontend expression lowering rather than libatomic calls. Risks/study notes: assumes inline support for 8-byte atomics on both tested ABIs; good reference for pre/post atomic expression value semantics.
