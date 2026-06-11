# Research: sources/llvm-project/clang/test/Index/index-many-call-ops.cpp

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/index-many-call-ops.cpp`
Stress test against recursion/stack overflow when indexing a huge chain of `operator()` calls. `struct S` defines `S &operator()();`, and `foo` executes an extremely long `s()()()...` expression; `UNSUPPORTED: ubsan` documents stack sensitivity. Integration role is robustness under pathological AST depth.
