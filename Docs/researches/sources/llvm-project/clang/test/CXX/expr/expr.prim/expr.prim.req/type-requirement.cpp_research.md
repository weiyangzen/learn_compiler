# Research: sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.req/type-requirement.cpp

Source group: `group-005096-fd7471c722b4`
Grouped report: `Docs/researches/groups/group-005096-fd7471c722b4_research.md`

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.req/type-requirement.cpp`
- Exhaustive type-requirement test for `typename ...;` inside requires-expressions. It covers alias templates, class templates, member types, non-type confusion, ambiguous lookup, incomplete types, constrained templates, variable templates misused as types, and dependent member templates.
- Important symbols are `identity_t`, `identity`, `r1`–`r9`, `chars_only`, `F`, `G`, `H`, `I`, and the `std_example` / `PR48656` namespaces. Integration is type-requirement lookup and substitution behavior; risks are mostly in subtle distinction between invalid type names, constraint failures, and hard syntax errors.
