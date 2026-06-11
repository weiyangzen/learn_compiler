# Research: sources/llvm-project/clang/lib/Tooling/Transformer/RewriteRule.cpp

Source group: `group-005010-3feb20662402`
Grouped report: `Docs/researches/groups/group-005010-3feb20662402_research.md`

## `sources/llvm-project/clang/lib/Tooling/Transformer/RewriteRule.cpp`
- Purpose: lowers high-level AST rewrite descriptions into concrete `Edit` lists and matcher sets.
- Important symbols: `translateEdits`, `editList`, `edit`, `noopEdit`, `flattenVector`, `changeTo`, `note`, `addInclude`; internal matcher plumbing via `BindingsMatcher`, `DynamicForEachDescendantMatcher`, `ApplyRuleCallback`, `rewriteDescendants`, `taggedMatchers`, `buildMatchers`, `findSelectedCase`.
- Dependencies/integration: sits between `RangeSelector`/`Stencil` and `Transformer`; uses dynamic AST matchers, `tooling::getFileRangeForEdit`, and `AtomicChange`-friendly `Edit` structures.
- Risks/study notes: edit translation silently aborts on non-editable ranges in some paths, and comments note semantic inconsistency versus `flatten`; matcher tagging (`TagN`, `RootID`) is central to case selection and recursive descendant rewriting.
