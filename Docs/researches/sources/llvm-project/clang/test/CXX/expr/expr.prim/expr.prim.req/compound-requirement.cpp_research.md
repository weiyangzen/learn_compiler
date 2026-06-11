# Research: sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.req/compound-requirement.cpp

Source group: `group-005096-fd7471c722b4`
Grouped report: `Docs/researches/groups/group-005096-fd7471c722b4_research.md`

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.req/compound-requirement.cpp`
- C++20 requires-expression tests for compound requirements `{ expr }`, optional `noexcept`, and trailing type constraints. It exercises substitution failure in both expressions and return-type requirements, value categories, and access checking inside return-type concepts.
- Important symbols are templates `r1`–`r11`, concepts `Same`, `Large`, and the `std_example` / `access_checks` namespaces. Integration is constraint normalization and diagnostic quality for compound requirements.
