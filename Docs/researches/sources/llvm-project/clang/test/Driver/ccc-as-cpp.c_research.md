# Research: sources/llvm-project/clang/test/Driver/ccc-as-cpp.c

Source group: `group-005806-0820ce15b869`
Grouped report: `Docs/researches/groups/group-005806-0820ce15b869_research.md`

## `sources/llvm-project/clang/test/Driver/ccc-as-cpp.c`
- Purpose: regression for cpp-mode handling of linker inputs.
- Key coverage: `%clang_cpp -lfoo -M` warns that linker input is unused instead of crashing.
- Dependencies/integration: preprocessor driver mode only.
- Risks/study notes: very small test, but it protects an old crash path.
