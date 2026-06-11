# Research: sources/llvm-project/clang/test/Parser/pragma-visibility2.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/pragma-visibility2.c`
- Purpose: codegen-facing check that `#pragma GCC visibility` affects symbol visibility.
- Key details: `v1` and `v3` should be emitted as hidden globals, while `v2` remains default; macro `push(foo)` is intentionally irrelevant to the pragma keyword.
- Integration/risk/study notes: integrates parser pragma state with LLVM IR emission.
