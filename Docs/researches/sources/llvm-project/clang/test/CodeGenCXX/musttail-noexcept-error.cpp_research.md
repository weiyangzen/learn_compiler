# Research: sources/llvm-project/clang/test/CodeGenCXX/musttail-noexcept-error.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/musttail-noexcept-error.cpp`
Purpose: negative test that `[[clang::musttail]]` is rejected in a `noexcept` function if the tail callee is potentially throwing. Key symbols are `ThrowingFunc` and `TestThrowingCallee`. Dependencies/integration: frontend semantic check before IR generation. Risks/study notes: documents safety rule for musttail in `noexcept` contexts.
