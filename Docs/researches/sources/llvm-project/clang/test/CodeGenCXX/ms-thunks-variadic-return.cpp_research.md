# Research: sources/llvm-project/clang/test/CodeGenCXX/ms-thunks-variadic-return.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ms-thunks-variadic-return.cpp`
Purpose: negative test for unsupported return-adjusting thunk generation with variadic arguments. Key symbols are `A::clone`, `B::clone`, and the expected compile-time diagnostic. Dependencies/integration: same MS thunk machinery as above. Risks/study notes: pure capability boundary test.
