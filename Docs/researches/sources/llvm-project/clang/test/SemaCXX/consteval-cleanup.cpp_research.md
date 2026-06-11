# Research: sources/llvm-project/clang/test/SemaCXX/consteval-cleanup.cpp

Source group: `group-006066-43c005c6636d`
Grouped report: `Docs/researches/groups/group-006066-43c005c6636d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/consteval-cleanup.cpp`
Purpose: AST-shape regression test for cleanup wrapping around consteval subexpressions and temporaries. `P` is a `consteval` constructor type, `A` and `B` add temporary destruction and heap cleanup, and `foo` / `foobar` / `bar` are checked with `FileCheck` for `ExprWithCleanups` placement. Integration role is AST/Sema stability for constant-evaluated temporaries; risk is structural regressions in cleanup emission, especially with blocks and the new interpreter.
