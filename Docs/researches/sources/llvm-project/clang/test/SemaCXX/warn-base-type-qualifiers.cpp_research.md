# Research: sources/llvm-project/clang/test/SemaCXX/warn-base-type-qualifiers.cpp

Source group: `group-006081-00ee8ed6f967`
Grouped report: `Docs/researches/groups/group-006081-00ee8ed6f967_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-base-type-qualifiers.cpp`
Purpose: checks `-Wignored-base-class-qualifiers` on `const`/`volatile`-qualified base-specifiers, including dependent aliases/templates. Important symbols are `A_Const`, `A_Const_Volatile`, template `E<T>`, and `G<T>`. Integration role: warning quality for ignored cv on base types. Study note: diagnostics retain both spelled alias and canonical type to make template cases understandable.
