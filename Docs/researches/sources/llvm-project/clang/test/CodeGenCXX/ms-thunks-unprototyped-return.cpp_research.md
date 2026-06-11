# Research: sources/llvm-project/clang/test/CodeGenCXX/ms-thunks-unprototyped-return.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ms-thunks-unprototyped-return.cpp`
Purpose: negative test that Clang diagnoses unsupported return-adjusting thunk generation when a parameter type is incomplete. Key symbols are `A::clone`, `B::clone`, `Incomplete`, and the expected error text. Dependencies/integration: MS thunk emission limits under `-fno-rtti-data`. Risks/study notes: documents a current unsupported case rather than intended codegen.
