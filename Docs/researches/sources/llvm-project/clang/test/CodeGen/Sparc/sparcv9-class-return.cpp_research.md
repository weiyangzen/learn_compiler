# Research: sources/llvm-project/clang/test/CodeGen/Sparc/sparcv9-class-return.cpp

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/Sparc/sparcv9-class-return.cpp`
Purpose: C++ ABI test for class/empty-base returns on SPARC V9. Important symbols are `Empty`, `Long`, and `foo1/foo2/foo3`; the checks show empty-class coercion to `i64`, whole-class return as `%class.Long`, and member extraction for scalar return. Integration role is Itanium C++ ABI lowering on top of SPARC V9 aggregate rules. Risk/study note: inheritance is minimal here, so more complex class layouts are not represented.
