# Research: sources/llvm-project/clang/test/Sema/attr-read-only-placement.cpp

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-read-only-placement.cpp`
Purpose: semantic test for `enforce_read_only_placement` on classes/structs, warning on objects that cannot live in read-only storage. Important cases are globals, arrays, local statics, forward declarations, inheritance/wrappers, mutable members, non-constexpr constructors, and documented `FIXME` gaps; integration role is storage-placement analysis, and study notes highlight intentionally unimplemented cases like heap/stack instances and transitive wrappers.
