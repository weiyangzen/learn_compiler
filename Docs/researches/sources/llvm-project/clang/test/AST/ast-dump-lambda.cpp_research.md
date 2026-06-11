# Research: sources/llvm-project/clang/test/AST/ast-dump-lambda.cpp

Source group: `group-005017-87b6d30f72cd`
Grouped report: `Docs/researches/groups/group-005017-87b6d30f72cd_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-lambda.cpp`
- Purpose: large lambda-feature matrix for both textual and JSON AST dumps, filtered to `test`.
- Important symbols/configuration: template function `test` creates lambdas covering `this` and `*this` capture, empty/void/implicit parameter lists, variadics, pack captures, default/value/reference/init captures, `constexpr`, `mutable`, `noexcept`, explicit/implicit return types, and attributes (`[[noreturn]]`). Checks inspect synthesized lambda class properties, capture fields, conversion operators, `__invoke`, and JSON `hasExplicitParameters`.
- Integration/risk/study notes: high-value reference for lambda AST encoding and capture lowering. Risks are output fragility and multiple known gaps/FIXMEs around JSON `hasExplicitParameters` and serialized undeclared details.
