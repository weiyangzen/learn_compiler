# Research: sources/llvm-project/clang/test/SemaCXX/recursive-lambda.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/recursive-lambda.cpp`
No-diagnostics test that recursive generic lambdas instantiated with different template arguments do not corrupt `LocalInstantiationScope`. Key symbols are `Number<v>`, `fun1`, and nested lambda `f(fs, i)` recursing from `Number<1>` to `Number<0>`. Integration role is template instantiation bookkeeping for lambdas; risk is assertion regressions rather than user-visible diagnostics.
