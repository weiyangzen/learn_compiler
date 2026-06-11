# Research: sources/llvm-project/clang/test/CodeGenHipStdPar/unsupported-builtins.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenHipStdPar/unsupported-builtins.cpp`
- Purpose: same unsupported-lowering pattern for unsupported builtin calls.
- Key items: kernel `foo()` calling `__builtin_ia32_pause`, check for `@__builtin_ia32_pause__hipstdpar_unsupported`.
- Role/risk/study: documents how hipstdpar quarantines host-only builtins.
