# Research: sources/llvm-project/clang/test/Sema/attr-overflow-behavior.cpp

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-overflow-behavior.cpp`
Purpose: C++ counterpart to the previous file, adding overload ambiguity, templates, casts, constexpr narrowing, canonical-type checks, and data-member support. Key cases are `TestOverload`, `func` overloads, forbidden `static_cast` to OBT pointers, and `DataMembers`; risk centers on C++ overload resolution and initialization semantics treating OBTs neither as plain ints nor as unrelated opaque types.
