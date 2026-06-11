# Research: sources/llvm-project/clang/test/CodeGenCXX/no-exceptions.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/no-exceptions.cpp`
Purpose: verifies a function with old-style dynamic exception specification compiles as `nounwind` when exceptions are disabled and emits a direct `call`, not `invoke`. Key symbols are `f() throw(int)` and `g()`. Dependencies/integration: no-exceptions mode on Darwin. Risks/study notes: this is really about IR exception edges, not about dynamic exception spec semantics themselves.
