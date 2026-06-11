# Research: sources/llvm-project/clang/include/clang/Tooling/Transformer/RangeSelector.h

Source group: `group-004818-1edfd6f72e5c`
Grouped report: `Docs/researches/groups/group-004818-1edfd6f72e5c_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Transformer/RangeSelector.h`
- Purpose: source-range combinator library over bound AST nodes.
- Important symbols: `RangeSelector`, `charRange`, `enclose`, `merge`, `before`, `after`, `between`, `node`, `statement`, `member`, `name`, `callArgs`, `constructExprArgs`, `statements`, `initListElements`, `elseBranch`, `expansion`.
- Dependencies: AST matchers, `CharSourceRange`, `MatchConsumer`.
- Integration role: standard selector vocabulary used by rewrite rules and stencils to target exact source spans.
- Risks/study notes: many selectors depend on source-location validity and macro-expansion interpretation. Deprecated `range(...)` overloads show API migration toward `enclose`.
