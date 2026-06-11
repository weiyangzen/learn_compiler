# Research: sources/llvm-project/clang/test/SemaCXX/cxx20-c99-designator.cpp

Source group: `group-006069-2f5f4099b636`
Grouped report: `Docs/researches/groups/group-006069-2f5f4099b636_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx20-c99-designator.cpp`
Purpose: ensures `-Wc99-designator` controls both initializer-override and reorder diagnostics for C++20 designated initializers. Important symbols are trivial `struct X` examples intentionally overriding `.a` and reordering `.b` then `.a`. Integration role is warning-group wiring rather than deep semantics; risk is diagnostic-group drift.
