# Research: sources/llvm-project/clang/test/SemaCXX/type-aware-new-delete-basic-free-declarations.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/type-aware-new-delete-basic-free-declarations.cpp`
Purpose: validates the declaration grammar/shape of free type-aware allocation functions. Important symbols: numerous valid operator declarations `#1`..`#14`, alias-based forms, and many invalid declarations with dependent or wrong-typed parameters. Dependencies/integration: pure parser/Sema rules for the extension, including what counts as `std::type_identity<T>`, required parameter positions, and restrictions on dependent parameter types. Risks/study notes: this is the grammar/specification anchor for free declarations; it separates “type-aware” recognition from ordinary overloaded allocation syntax.
