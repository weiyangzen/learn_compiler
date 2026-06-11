# Research: sources/llvm-project/clang/test/SemaCXX/lambda-as-default-parameter.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/lambda-as-default-parameter.cpp`
Purpose: diagnoses use of an incomplete type as a default argument object initialized by a lambda body referencing that same parameter name. Symbols/config: forward-declared `struct a;`, declaration `void b(a c = [] { return c; });`. Dependencies/integration: parser/semantic interaction between default arguments, lambdas, and incomplete types. Risks/study: both the incomplete parameter object and lambda body reference are relevant to the failure.
