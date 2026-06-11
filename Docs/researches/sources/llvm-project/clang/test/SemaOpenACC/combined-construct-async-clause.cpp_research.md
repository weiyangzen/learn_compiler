# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-async-clause.cpp

Source group: `group-006086-cfdbd628d42e`
Grouped report: `Docs/researches/groups/group-006086-cfdbd628d42e_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-async-clause.cpp`
Purpose: C++ counterpart for `async` expression typing, especially conversion rules. Important fixtures are `CorrectConvert`, `ExplicitConvertOnly`, `AmbiguousConvert`, incomplete type pointers, scoped/unscoped enums, and templated `TestInst<T>` using nested type aliases and static constexpr members. Integration role: verifies that OpenACC integer-expression checking respects C++ implicit conversion rules, rejects explicit-only and ambiguous conversions, and propagates template instantiation notes. Risk/study note: this file is sensitive to overload resolution and conversion ranking changes.
