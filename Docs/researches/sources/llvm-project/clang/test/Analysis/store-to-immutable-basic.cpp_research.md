# Research: sources/llvm-project/clang/test/Analysis/store-to-immutable-basic.cpp

Source group: `group-005047-113b6c8ceb59`
Grouped report: `Docs/researches/groups/group-005047-113b6c8ceb59_research.md`

## `sources/llvm-project/clang/test/Analysis/store-to-immutable-basic.cpp`
- Purpose: extends immutable-store coverage to C++ reference semantics, string literals, and const subobjects inside aggregates.
- Important config/symbols: const references, non-const references bound via casts, string literal write, `MultipleLayerStruct` with `const` scalar and array members, and a `const` global struct with a non-const field.
- Dependencies/integration: exercises how the checker maps C++ reference bindings back to the underlying region and whether enclosing `const` on an aggregate makes even non-const members effectively immutable.
- Risks/study notes: includes a documented gap: string literal mutation “should warn in C mode too.” The `MLS[10]` cases are specifically about preserving immutability through array-element and nested-member region descent.
