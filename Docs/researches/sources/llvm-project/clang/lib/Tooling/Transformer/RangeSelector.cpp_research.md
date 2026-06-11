# Research: sources/llvm-project/clang/lib/Tooling/Transformer/RangeSelector.cpp

Source group: `group-005010-3feb20662402`
Grouped report: `Docs/researches/groups/group-005010-3feb20662402_research.md`

## `sources/llvm-project/clang/lib/Tooling/Transformer/RangeSelector.cpp`
- Purpose: implements `transformer::RangeSelector` combinators that turn AST match results into source ranges for rewrite actions.
- Important symbols: error helpers (`invalidArgumentError`, `typeError`, `missingPropertyError`), node lookup (`getNode`), token scanners (`findPreviousTokenStart`, `findPreviousTokenKind`), selector builders such as `before`, `after`, `node`, `statement`, `merge`, `name`, `member`, `statements`, `callArgs`, `constructExprArgs`, `initListElements`, `elseBranch`, `expansion`.
- Dependencies/integration: depends on AST matcher bound nodes, `Lexer`, `SourceManager`, and `tooling::getExtendedRange` / `maybeExtendRange`; these selectors feed `Stencil` and `RewriteRule` edit generation.
- Risks/study notes: macro handling is intentionally conservative and repeatedly marked `FIXME`; token-vs-char-range conversion is a recurring correctness boundary, especially in `after`, `merge`, and argument-range extraction.
