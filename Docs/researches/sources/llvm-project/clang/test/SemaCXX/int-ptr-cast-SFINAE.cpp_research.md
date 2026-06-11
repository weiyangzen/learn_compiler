# Research: sources/llvm-project/clang/test/SemaCXX/int-ptr-cast-SFINAE.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/int-ptr-cast-SFINAE.cpp`
Purpose: checks that invalid pointer arithmetic assignment (`a -= b` on pointers) behaves correctly inside SFINAE detection machinery. Symbols/config: helper metaprogramming `select`, `true_type`/`false_type`, `test<T>`, and `has_minus_assign`. Dependencies/integration: semantic error in unevaluated/substitution context should drive trait selection and failing `static_assert`. Risks/study: demonstrates how non-SFINAE-friendly expressions can still be probed via `sizeof(expr,1)` tricks.
