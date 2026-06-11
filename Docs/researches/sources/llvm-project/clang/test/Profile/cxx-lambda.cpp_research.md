# Research: sources/llvm-project/clang/test/Profile/cxx-lambda.cpp

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Profile/cxx-lambda.cpp`
Purpose: tests separate instrumentation of a function and its internal lambda closure call operator, across generate and use modes. Important symbols are `lambdas`, lambda `operator()`, their `__profc_*` globals, and branch-weight metadata for outer and inner bodies. Integration role: proves outlined closure methods get independent profile identities and weights. Study note: the lambda counter name uses the synthetic file+closure mangling.
