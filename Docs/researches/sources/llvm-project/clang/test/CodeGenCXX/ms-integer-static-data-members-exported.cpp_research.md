# Research: sources/llvm-project/clang/test/CodeGenCXX/ms-integer-static-data-members-exported.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ms-integer-static-data-members-exported.cpp`
Purpose: ensures integer-like in-class static member definitions inside a `dllexport` class are emitted even if unreferenced. Key symbols are `S::x`, `S::y`, and nested `NonExported::z`, with the latter intentionally absent. Dependencies/integration: MS extensions, export semantics, and ODR constant emission. Risks/study notes: nested class non-inheritance of `dllexport` is the main edge case.
