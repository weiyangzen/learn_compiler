# Research: sources/llvm-project/clang/test/AST/ByteCode/lambda.cpp

Source group: `group-005012-7bdeffaf028c`
Grouped report: `Docs/researches/groups/group-005012-7bdeffaf028c_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/lambda.cpp`
Constexpr lambda regression suite under C++20. It covers captures by copy/reference, nested lambdas, division-by-zero propagation through lambda call operators, lambda parameters in templates, lambda-to-function-pointer conversion (including generic lambdas), capturing `this`, lambdas as NTTP defaults (`GH62611`), APValue storage of captured lambdas, `[*this]` capture, consteval lambdas, and invalid capture scenarios; integration role is closure-object evaluation and conversion semantics.
