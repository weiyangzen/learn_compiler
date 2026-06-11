# Research: sources/llvm-project/clang/test/SemaCXX/cxx11-gnu-attrs.cpp

Source group: `group-006068-51d1137cd58a`
Grouped report: `Docs/researches/groups/group-006068-51d1137cd58a_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx11-gnu-attrs.cpp`
Purpose: validates GNU attribute handling in C++11 mode, both invalid placements and accepted spellings. Important symbols: unknown/ignored attributes, calling-convention attributes on unsupported targets, aliases, `cleanup`, `deprecated`, `nonnull`, `noreturn`, and `packed`. Dependencies are target-specific attribute support and Clang’s attribute appertainment rules. Integration role: keeps GNU attribute diagnostics consistent and checks attributes attached to functions, variables, pointers, and structs. Study note: the `noreturn` cases are good examples of attribute binding to declarators versus types.
