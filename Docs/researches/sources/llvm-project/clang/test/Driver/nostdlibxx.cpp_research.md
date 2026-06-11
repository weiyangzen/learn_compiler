# Research: sources/llvm-project/clang/test/Driver/nostdlibxx.cpp

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/nostdlibxx.cpp`
- Purpose: verifies `-nostdlib++` suppresses default C++ runtime libraries but keeps C/math libs and preserves explicit user `-lstdc++`.
- Important configuration: checks absence of `-lstdc++`/`-lc++` by default, presence of `-lm`, and no rewrite of explicit `-lstdc++` under `-stdlib=libc++`.
- Dependencies/integration: C++ linker-line construction.
- Risks/study notes: complements `nodefaultlib.c` for C++-specific behavior.
