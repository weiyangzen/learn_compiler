# Research: sources/llvm-project/clang/test/SemaCXX/nullability_redecl.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/nullability_redecl.cpp`
Checks that nullability-capable class declarations can be forward-declared, redeclared, and used through aliases without losing the class-level `_Nullable` marker, while non-nullability-capable incomplete types still reject `_Nonnull`. `Foo`, `Bar`, and `std::unique_ptr` are the key redeclaration probes. Integration is redeclaration merging for nullability-on-classes.
