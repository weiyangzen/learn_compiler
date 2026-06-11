# Research: sources/llvm-project/clang/test/DebugInfo/CXX/codeview-nested-types.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/codeview-nested-types.cpp`
Purpose: validates CodeView metadata for nested enums, typedefs, anonymous unions/structs, and named-but-unnamed-member aggregates within a class. Key symbol is `HasNested` and its many inner declarations plus global `f`. Study note: this is a precise reference for how CodeView names anonymous member types (`<unnamed-type-...>` identifiers).
