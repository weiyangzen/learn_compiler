# Research: sources/llvm-project/clang/test/CodeGenCXX/musttail-noexcept.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/musttail-noexcept.cpp`
Purpose: positive coverage for `musttail` in `noexcept` functions, including after a throwing call and in recursion. Key symbols are `NoexceptCallee`, `ThrowingFunc`, `TestNoexcept`, `TestMixedCallNoexcept`, and `TestRecursive`. Dependencies/integration: exceptions enabled, with terminate landing pad emitted only for the non-tail throwing call. Risks/study notes: useful contrast with the previous negative test.
