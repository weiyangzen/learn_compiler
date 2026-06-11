# Research: sources/llvm-project/clang/test/CodeGenCXX/personality.cpp

Source group: `group-005792-b49292ce8be9`
Grouped report: `Docs/researches/groups/group-005792-b49292ce8be9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/personality.cpp`
Purpose: ensures Clang selects the right personality routine for C++ EH and SEH across targets and exception models. Important symbols: `f` with C++ catch-all and `h` with `__try/__finally`; checks cover GNU DWARF/SEH/SJLJ, MSVC, AIX, and z/OS personalities. Dependencies/integration: target triples and `-exception-model=` permutations drive all behavior. Risks/study notes: pure ABI/toolchain integration test; wrong personality breaks unwinding globally.
