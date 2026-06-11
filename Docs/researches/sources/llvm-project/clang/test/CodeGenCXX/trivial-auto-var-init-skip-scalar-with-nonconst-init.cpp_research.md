# Research: sources/llvm-project/clang/test/CodeGenCXX/trivial-auto-var-init-skip-scalar-with-nonconst-init.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/trivial-auto-var-init-skip-scalar-with-nonconst-init.cpp`
Exercises the selective auto-init heuristic: self-referential scalar initializers must still be initialized, ordinary scalar calls should not be, while nonscalars get conservative init. The cases span ints, pointers, GNU statement expressions, lambdas, `_Complex`, and a struct `C`. This is a good study file for the boundary between correctness-driven and redundant hardening stores.
