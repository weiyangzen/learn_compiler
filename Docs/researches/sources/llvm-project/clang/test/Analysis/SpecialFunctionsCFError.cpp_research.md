# Research: sources/llvm-project/clang/test/Analysis/SpecialFunctionsCFError.cpp

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/SpecialFunctionsCFError.cpp`
Checker test for `osx.coreFoundation.CFError` special functions. Constructors and placement-like `operator delete` overloads that accept `CFErrorRef*` should not warn, but a callable `operator()(CFErrorRef*)` should, because a CFError-producing API conventionally needs a non-void result to signal failure. Integration role is API-convention diagnostics, not memory modeling.
