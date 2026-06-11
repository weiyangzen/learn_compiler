# Research: sources/llvm-project/clang/test/SemaCXX/cxx20-designated-initializer-fixits.cpp

Source group: `group-006069-2f5f4099b636`
Grouped report: `Docs/researches/groups/group-006069-2f5f4099b636_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx20-designated-initializer-fixits.cpp`
Purpose: AST-diagnostic/fix-it test for reorder and duplicate designated initializer corrections. Important symbols are `CHECK:` lines consumed by `FileCheck`, plus aggregate examples with bit-fields, inheritance, and anonymous structs from prior aggregate tests. Integration role is diagnostic quality coverage: emitted fix-it ranges and replacements must match stable source locations.
