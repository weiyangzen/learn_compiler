# Research: sources/llvm-project/clang/test/SemaCXX/lambda-unevaluated.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/lambda-unevaluated.cpp`
- `Purpose / integration`: Broad C++20/C++23 test for lambdas inside unevaluated or substitution-sensitive contexts: NTTPs, `decltype`, `sizeof`, `noexcept`, constraints, trailing return types, default args, and static lambdas. It validates that lambdas still instantiate and diagnose correctly where required.
- `Key points`: Uses `Nothing`, `NothingT`, concepts, overload ambiguity tests (`PR52073`), out-of-line mismatch tests (`GH51416`), constraint-substitution tests (`lambda_in_constraints`, `GH88081`), and static lambdas under C++23. Study the expected notes: many cases are about diagnostic path quality (“while substituting into a lambda expression here”), not just acceptance/rejection.
