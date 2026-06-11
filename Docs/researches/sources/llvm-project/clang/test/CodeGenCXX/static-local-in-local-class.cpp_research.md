# Research: sources/llvm-project/clang/test/CodeGenCXX/static-local-in-local-class.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/static-local-in-local-class.cpp`
Regression suite for static locals referenced from nested local classes, lambdas, blocks, deduced-return helpers, and label-address initializers before the enclosing function body has been emitted. The important behavior is that deferred internal globals such as `l1`, `n`, or `q` still materialize when only inner call operators are emitted. Risks are emission-order crashes and missing static-local definitions for nested synthesized functions.
