# Research: sources/llvm-project/clang/test/PCH/cxx23-deducing-this-lambda.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx23-deducing-this-lambda.cpp`
Purpose: regression for C++23 explicit object parameter lambdas and by-value `*this` capture through PCH. Important symbols are `S::f()` returning `[ *this ] (this auto&&)`, inner lambda `[y](this auto&&)`, and expected errors on assigning to captured-by-copy members/locals when instantiated in `TEST`. Dependencies/integration: deducing-`this`, lambda capture dependence, and template instantiation diagnostics. Risk/study note: explicit-object-parameter lambdas are new and interact nontrivially with capture mutability.
