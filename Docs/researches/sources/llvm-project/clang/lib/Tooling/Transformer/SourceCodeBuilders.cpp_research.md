# Research: sources/llvm-project/clang/lib/Tooling/Transformer/SourceCodeBuilders.cpp

Source group: `group-005010-3feb20662402`
Grouped report: `Docs/researches/groups/group-005010-3feb20662402_research.md`

## `sources/llvm-project/clang/lib/Tooling/Transformer/SourceCodeBuilders.cpp`
- Purpose: builds syntactically correct expression fragments for rewrites, adding/removing `*`, `&`, `.`, `->`, and parentheses as needed.
- Important symbols: `reallyIgnoreImplicit`, `mayEverNeedParens`, `needParensAfterUnaryOperator`, `isKnownPointerLikeType`, `buildParens`, `buildDereference`, `buildAddressOf`, `buildDot`, `buildArrow`, `buildAccess`.
- Dependencies/integration: consumes `Expr` AST nodes plus `tooling::getText`; used by `Stencil` unary operations and member-access synthesis.
- Risks/study notes: correctness depends on precedence heuristics and on the curated list of “pointer-like” types (`std::optional`, `llvm::Expected`, smart pointers). If that list drifts from real usage, generated rewrites can be syntactically valid but semantically wrong.
