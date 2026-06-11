# Research: sources/llvm-project/clang/test/CodeGenCXX/cfi-vcall-check-after-args.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cfi-vcall-check-after-args.cpp`
- Purpose: regression ensuring vcall CFI check happens after evaluation of call arguments.
- Key pieces: `A::f(int)`, side-effectful `g()`, and `f(A*) { a->f(g()); }`.
- Integration / risks / study notes: this is an order-of-evaluation test; changing check placement could incorrectly suppress side effects or alter observable behavior.
