# Research: sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.req/simple-requirement.cpp

Source group: `group-005096-fd7471c722b4`
Grouped report: `Docs/researches/groups/group-005096-fd7471c722b4_research.md`

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.req/simple-requirement.cpp`
- Tests simple requirements `expr;` inside requires-expressions, including invalid expressions, deleted overloads, construction expressions, polymorphic `typeid` becoming potentially evaluated, and nuanced access control in requires, concepts, and trailing requires-clauses.
- Important symbols are `r1`–`r7`, `std_example::C`, and the large `access_checks` namespace. Integration is simple-requirement semantics plus access-check timing; this file is especially useful for comparing hard errors vs substitution failure.
