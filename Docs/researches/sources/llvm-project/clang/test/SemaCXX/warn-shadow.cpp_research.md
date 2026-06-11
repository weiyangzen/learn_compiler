# Research: sources/llvm-project/clang/test/SemaCXX/warn-shadow.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-shadow.cpp`
Purpose: broad non-lambda `-Wshadow-all` coverage across namespaces, fields, typedefs, aliases, constructor parameters, inherited members, structured bindings, and linkage specs. Important study points are selective non-warnings (typedef/value shadow asymmetry, declarations vs definitions) and note-rich inherited-member cases; integration is full scope/category-aware shadow classification.
