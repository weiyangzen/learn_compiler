# Research: sources/llvm-project/clang/test/SemaCXX/deprecated-builtins.cpp

Source group: `group-006071-97f307cbe60b`
Grouped report: `Docs/researches/groups/group-006071-97f307cbe60b_research.md`

## `sources/llvm-project/clang/test/SemaCXX/deprecated-builtins.cpp`
Purpose: checks warnings and errors for deprecated Clang type-trait builtins, including replacement suggestions and empty-argument diagnostics. Symbols are calls like `__has_nothrow_copy`, `__has_trivial_assign`, and `__reference_binds_to_temporary`. Integration role: diagnostic UX test for builtin deprecations; risk is message drift or missing compatibility aliases.
