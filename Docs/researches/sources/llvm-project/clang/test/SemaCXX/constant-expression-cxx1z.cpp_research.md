# Research: sources/llvm-project/clang/test/SemaCXX/constant-expression-cxx1z.cpp

Source group: `group-006065-47ac60c9e041`
Grouped report: `Docs/researches/groups/group-006065-47ac60c9e041_research.md`

## `sources/llvm-project/clang/test/SemaCXX/constant-expression-cxx1z.cpp`
- Purpose: C++17 (`c++1z`) constexpr/regression suite for features and rules that changed after C++14, including aggregate bases, noexcept function types, `if constexpr`, sequencing, and lambda call indirection.
- Important symbols/config/deps: namespaces `BaseClassAggregateInit`, `NoexceptFunctionTypes`, `PR37585`, `EvalOrder`, `LambdaCallOp`; `SEQ(...)` macros encode evaluation-order assertions using a `seq_checker`.
- Integration role/risk/study: relatively compact but strategically important for P0145R3 sequencing and C++17 aggregate changes; useful when modifying expression evaluation order or constexpr handling of function-pointer/lambda calls, since it turns subtle sequencing guarantees into compile-time pass/fail checks.
