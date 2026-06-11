# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-new.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-new.cpp`
Purpose: checks MSVC-compatible overload resolution for placement `new`/`new[]`, especially fallback from array form to scalar form. Key symbols are global `operator new(size_t, arbitrary_t)`, global `operator new[](size_t, arbitrary2_t)`, and namespace `PR13164` classes `S` and `T`. Dependencies/integration: tests only codegen-visible operator selection by mangled callee name. Risks/study notes: main hazard is silently picking the wrong allocation function for array syntax when class/global candidates differ.
