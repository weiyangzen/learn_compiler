# Research: sources/llvm-project/clang/test/CodeGenCXX/ms_struct.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ms_struct.cpp`
Purpose: tests `__ms_struct__` layout/codegen on Darwin, especially virtual inheritance object layout and constructor field placement. Key symbols are `VBase`, `Base`, `Derived`, and the checked LLVM structural types and constructor GEP/store. Dependencies/integration: Microsoft struct layout attribute on non-Windows target. Risks/study notes: useful when studying layout divergence between host ABI and explicit MS layout mode.
