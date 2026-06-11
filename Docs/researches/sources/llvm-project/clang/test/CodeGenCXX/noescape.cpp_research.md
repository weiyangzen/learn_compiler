# Research: sources/llvm-project/clang/test/CodeGenCXX/noescape.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/noescape.cpp`
Purpose: verifies `__attribute__((noescape))` propagates to IR as `captures(none)` on parameters in ctors, methods, virtual calls, operator new, lambdas, function pointers, and block captures with byref references. Important symbols are `S`, placement `operator new`, `test0`–`test3`, and `TestByref::test`. Dependencies/integration: Clang parameter-attribute lowering and blocks support. Risks/study notes: good cross-feature survey of where `noescape` survives past the frontend.
