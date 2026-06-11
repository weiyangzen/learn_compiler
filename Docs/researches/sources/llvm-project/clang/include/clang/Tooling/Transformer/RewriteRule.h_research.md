# Research: sources/llvm-project/clang/include/clang/Tooling/Transformer/RewriteRule.h

Source group: `group-004818-1edfd6f72e5c`
Grouped report: `Docs/researches/groups/group-004818-1edfd6f72e5c_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Transformer/RewriteRule.h`
- Purpose: core rewrite-rule definition layer for Transformer, including edits, edit generators, metadata, rule composition, and matcher synthesis hooks.
- Important symbols: `EditKind`, `Edit`, `ASTEdit`, `EditGenerator`, `TextGenerator`, `RewriteRuleBase`, `RewriteRuleWith<T>`, `makeRule`, `applyFirst`, `rewriteDescendants`, `addInclude`, `changeTo`, `remove`, `insertBefore/After`, `stripMetadata`, `RootID`.
- Dependencies: AST matchers, `AtomicChange`, `MatchConsumer`, `RangeSelector`, LLVM `Any`, vectors, errors.
- Integration role: declarative IR between matcher results and concrete text/include edits; consumed by `Transformer`.
- Risks/study notes: conflict detection is intentionally delegated to consumers/`AtomicChange`. Several APIs are dual-purpose low-level/public, and metadata plus edit generation can fail independently. `buildMatchers` forbids `QualType`/`Type`-only matchers for rewrite applicability.
