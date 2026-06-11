# Research: sources/llvm-project/clang/test/SemaCXX/class-names.cpp

Source group: `group-006064-e189ba78c6a0`
Grouped report: `Docs/researches/groups/group-006064-e189ba78c6a0_research.md`

## `sources/llvm-project/clang/test/SemaCXX/class-names.cpp`
Purpose: tests class/function/enum name lookup across C++’s separate tag and ordinary identifier namespaces. Important symbols: `C`, `D`, `A`, `B`, `E`. Dependencies/config: basic verify test. Integration role: checks legal reuse, ambiguity points, and tag-kind mismatch errors. Risks/study notes: small but foundational name-lookup regression coverage.
