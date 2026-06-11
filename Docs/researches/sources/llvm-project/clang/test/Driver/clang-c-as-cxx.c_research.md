# Research: sources/llvm-project/clang/test/Driver/clang-c-as-cxx.c

Source group: `group-005806-0820ce15b869`
Grouped report: `Docs/researches/groups/group-005806-0820ce15b869_research.md`

## `sources/llvm-project/clang/test/Driver/clang-c-as-cxx.c`
- Purpose: regression for `clang++` compiling `.c` inputs as C++.
- Key coverage: emits a deprecation warning and forwards `-x c++` to cc1.
- Dependencies/integration: `%clangxx -###`.
- Risks/study notes: this is visible user-facing behavior, not just internal mode selection.
