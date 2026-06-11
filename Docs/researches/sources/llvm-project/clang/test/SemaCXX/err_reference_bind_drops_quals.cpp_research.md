# Research: sources/llvm-project/clang/test/SemaCXX/err_reference_bind_drops_quals.cpp

Source group: `group-006072-c8e5acb67a61`
Grouped report: `Docs/researches/groups/group-006072-c8e5acb67a61_research.md`

## `sources/llvm-project/clang/test/SemaCXX/err_reference_bind_drops_quals.cpp`
- Purpose: ensures reference binding diagnostics accurately report dropped qualifiers on pointer typedefs, including `const`, `volatile`, and `__restrict__`.
- Important configuration: plain `-verify`; `restrict` macro aliases `__restrict__`.
- Important symbols: `ptr` typedef and `test1(...)` with many reference bindings.
- Dependencies/integration: exercises reference initialization plus qualifier decomposition on typedef-expanded pointer types, which is easy to get wrong in diagnostics.
- Risks: relies on exact qualifier-set wording (`const volatile __restrict__` etc.); any normalization/order change affects expectations.
- Study notes: good reference for how Clang models qualifiers on the pointer itself versus the pointee when typedefs hide the spelling.
