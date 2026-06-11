# Research: sources/llvm-project/clang/test/CodeGen/builtin-sponentry.c

Source group: `group-005755-5755130cbe7c`
Grouped report: `Docs/researches/groups/group-005755-5755130cbe7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin-sponentry.c`
Windows ARM/AArch64 test for `__builtin_sponentry`. It only verifies that the builtin lowers to `llvm.sponentry.p0()` and returns a pointer, so its role is ABI-stack-entry exposure rather than arithmetic semantics.
