# Research: sources/llvm-project/clang/test/CodeGenCXX/ms-inheriting-ctor.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ms-inheriting-ctor.cpp`
Purpose: checks linkage/comdat policy difference between synthesized inheriting constructors and ordinary template constructors on MSVC ABI. Key symbols are `B<bool>`’s inheriting ctor and `c<e,b>`’s non-inheriting ctor. Dependencies/integration: Windows constructor mangling, exception-enabled codegen, and COMDAT emission. Risks/study notes: regression focus is subtle linkage, not runtime behavior.
