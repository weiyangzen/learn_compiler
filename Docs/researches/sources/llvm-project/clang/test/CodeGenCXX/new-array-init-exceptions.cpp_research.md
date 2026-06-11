# Research: sources/llvm-project/clang/test/CodeGenCXX/new-array-init-exceptions.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/new-array-init-exceptions.cpp`
Purpose: verifies partially initialized `new[]` with braced initializers correctly cleans up constructed elements and frees storage on constructor throw. Key symbols are `Throws`, `cleanup(int)`, and `cleanup()`. Dependencies/integration: exceptions enabled, array initialization loops, and EH landing pads. Risks/study notes: asserts shared lpad cleanup behavior across explicit and implicit remaining-element initialization.
