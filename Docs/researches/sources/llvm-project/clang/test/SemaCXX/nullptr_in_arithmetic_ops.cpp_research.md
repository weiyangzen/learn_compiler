# Research: sources/llvm-project/clang/test/SemaCXX/nullptr_in_arithmetic_ops.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/nullptr_in_arithmetic_ops.cpp`
Counterpart to `NULL` arithmetic but for true `nullptr`, which should hard-error rather than warn in arithmetic/comparison contexts. It also checks valid equality/inequality with pointer-like entities. Integration is built-in operator selection for `std::nullptr_t`.
