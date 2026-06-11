# Research: sources/llvm-project/clang/test/CodeGenCXX/msabi-swiftcall-cc.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/msabi-swiftcall-cc.cpp`
Purpose: similar mangling coverage for `__swiftcall__` and `__preserve_most__` across x86 and x64 Windows. Key symbols are `f/p`, `g/q`, namespace variants, and methods `S::m` and `T::m`. Dependencies/integration: calling-convention-specific mangling differences by target width. Risks/study notes: handy side-by-side reference for member-function encodings under alternate CCs.
