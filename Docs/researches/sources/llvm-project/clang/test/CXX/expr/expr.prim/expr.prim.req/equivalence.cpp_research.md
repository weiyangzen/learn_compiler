# Research: sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.req/equivalence.cpp

Source group: `group-005096-fd7471c722b4`
Grouped report: `Docs/researches/groups/group-005096-fd7471c722b4_research.md`

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.req/equivalence.cpp`
- Redeclaration-equivalence test for requires-clauses. It varies type requirements, expression requirements, nested requirements, parameter lists, and order to show which syntactic/semantic changes produce “requires clause differs”.
- Important symbols are `r1`–`r13` and concepts `C1`/`C2`. Integration is template redeclaration matching; study note is that this file is about structural equivalence, not satisfiability.
