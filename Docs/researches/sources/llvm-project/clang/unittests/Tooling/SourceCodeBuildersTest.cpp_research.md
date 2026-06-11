# Research: sources/llvm-project/clang/unittests/Tooling/SourceCodeBuildersTest.cpp

Source group: `group-006130-ce1a87466666`
Grouped report: `Docs/researches/groups/group-006130-ce1a87466666_research.md`

## `sources/llvm-project/clang/unittests/Tooling/SourceCodeBuildersTest.cpp`
- Purpose: tests expression/text-building helpers from `Transformer/SourceCodeBuilders.h`, especially parentheses and access-form synthesis.
- Important symbols/configuration: `wrapSnippet()` synthesizes a small TU with smart-pointer-like types and inheritance; `matchStmt()` builds an AST via `buildASTFromCodeWithArgs`; helpers `testPredicate()`, `testPredicateOnArg()`, `testBuilder()`, and `testBuildAccess()` drive cases for `needParensAfterUnaryOperator`, `mayEverNeedParens`, `isKnownPointerLikeType`, `buildParens`, `buildAddressOf`, `buildDereference`, `buildDot`, `buildArrow`, and `buildAccess`. `PLTClass` changes pointer-like interpretation.
- Dependencies: AST matchers, `Tooling.h`, `Transformer/SourceCodeBuilders.h`, LLVM support matchers, gmock/gtest.
- Integration role: codifies how transformer utilities print valid source snippets when adapting expressions between value, pointer, and smart-pointer forms.
- Risks: these helpers are syntax-sensitive and rely on AST normalization choices such as ignored implicit nodes and elidable constructors; custom “Smart” type demonstrates that only known pointer-like classes receive special treatment.
- Study notes: this is the best map for the text-generation rules used by higher-level transformer stencils; follow the tests by operation family rather than in declaration order.
