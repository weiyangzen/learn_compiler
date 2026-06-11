# Research: sources/llvm-project/clang/test/CodeGenCXX/mips-size_t-ptrdiff_t.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mips-size_t-ptrdiff_t.cpp`
Purpose: verifies ABI-correct underlying types for `size_t` and `ptrdiff_t` by observing mangled names and selected `operator new/new[]` overloads. Key cases are O32, N32, and N64 checks around `_Znwj` vs `_Znwm` and mangled parameter types for `size_t_arg`/`ptrdiff_t_arg`. Dependencies/integration: target ABI affects both overload resolution and symbol mangling. Risks/study notes: this is about exact typedef identity, not just width.
