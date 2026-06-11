# Research: sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.req/requires-expr.cpp

Source group: `group-005096-fd7471c722b4`
Grouped report: `Docs/researches/groups/group-005096-fd7471c722b4_research.md`

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.req/requires-expr.cpp`
- General requires-expression tests covering simple, nested, type, and compound requirements; boolean type of `requires`; unevaluated-context behavior; dependent invalid members; and parser diagnostics for illegal `void` parameters.
- Important symbols are `same_as`, `Y::r`, templates `r1`–`r4`, and namespace `GH109538`. Integration is the umbrella sanity file for raw requires-expression parsing/evaluation.
