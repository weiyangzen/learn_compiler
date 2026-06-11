# Research: sources/llvm-project/clang/test/Parser/objcxx11-invalid-lambda.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/objcxx11-invalid-lambda.cpp`
- Purpose: Objective-C++ recovery test for malformed lambda capture syntax.
- Key details: capture list with `bar(` and undeclared `foo_undeclared()` should produce balanced-paren notes, a C++14 capture-extension warning, and parse failures at the lambda close.
- Integration/risk/study notes: mixed ObjC++ + lambda parsing edge case.
