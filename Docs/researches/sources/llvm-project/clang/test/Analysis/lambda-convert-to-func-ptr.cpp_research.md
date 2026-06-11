# Research: sources/llvm-project/clang/test/Analysis/lambda-convert-to-func-ptr.cpp

Source group: `group-005042-8bcd702b37d3`
Grouped report: `Docs/researches/groups/group-005042-8bcd702b37d3_research.md`

## `sources/llvm-project/clang/test/Analysis/lambda-convert-to-func-ptr.cpp`
- Purpose: confirms analyzer support for non-capturing lambdas converting to function pointers.
- Key configuration: C++11, `core,debug.ExprInspection`, `inline-lambdas=true`.
- Important symbols: direct conversion `int (*)() = []{...};`, parameterized conversion, and `callBack(int (*)(int), int)`.
- Dependencies: no headers; relies on language-level lambda-to-function-pointer conversion.
- Integration role: ensures the analyzer can evaluate calls through converted lambdas and through function-parameter callbacks.
- Risks/study notes: intentionally minimal; failure here usually indicates broken call modeling or lambda inlining, not dataflow complexity.
