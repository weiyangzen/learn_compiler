# Research: sources/llvm-project/clang/test/CodeGenCXX/nonconst-init.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/nonconst-init.cpp`
Purpose: simple check that a global initializer invoking `a()` is emitted as runtime initialization. Key symbols are function `a()` and global `x`. Dependencies/integration: standard global init lowering. Risks/study notes: small smoke test for non-constant aggregate initialization.
