# Research: sources/llvm-project/clang/test/PCH/cxx20-unevaluated-lambda.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx20-unevaluated-lambda.cpp`
Purpose: tests unevaluated lambda expressions in a trailing return type survive PCH. Important symbol is `template<typename T> auto f() -> decltype([]{ return T(42); });` and later `static_assert(decltype(f<int>())()() == 42);`. Dependencies/integration: lambda ASTs in unevaluated contexts and nested call operator instantiation. Risk/study note: unevaluated lambdas are a newer corner case.
