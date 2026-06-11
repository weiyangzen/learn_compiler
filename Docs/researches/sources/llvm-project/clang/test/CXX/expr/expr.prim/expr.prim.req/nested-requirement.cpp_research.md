# Research: sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.req/nested-requirement.cpp

Source group: `group-005096-fd7471c722b4`
Grouped report: `Docs/researches/groups/group-005096-fd7471c722b4_research.md`

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.req/nested-requirement.cpp`
- Tests nested requirements `requires <constraint>;` inside requires-expressions, including satisfaction diagnostics, substitution failures, short-circuiting behavior, and some known FIXME cases. It also includes a no-crash regression for malformed deduction-guide syntax.
- Important symbols are `r1`–`r4`, `std_example::{C1,C2,D}`, `SubstitutionFailureNestedRequires::*`, and `no_crash_D138914::j`. Integration is constraint evaluation inside nested requirements.
