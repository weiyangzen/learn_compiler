# Research: sources/llvm-project/clang/lib/Format/TokenAnnotator.h

Source group: `group-004913-4aa1b15abea7`
Grouped report: `Docs/researches/groups/group-004913-4aa1b15abea7_research.md`

## `sources/llvm-project/clang/lib/Format/TokenAnnotator.h`

Defines the post-parse annotation layer between `UnwrappedLine` parsing and final line breaking. `AnnotatedLine` wraps parser output, stitches token `Previous`/`Next` chains, owns nested child lines, and records formatting-facing metadata such as `Type`, scope depth, preprocessor state, `Affected`, `ContainsMacroCall`, and `ReturnTypeWrapped`.

Important symbols:
- `LineType` classifies logical lines for later spacing/breaking rules (`LT_AccessModifier`, `LT_ObjCMethodDecl`, `LT_RequiresExpression`, etc.).
- `ScopeType` tracks semantic nesting categories used by annotation logic.
- `AnnotatedLine::mightBeFunctionDefinition()`, `startsWithNamespace()`, `startsWithExportBlock()` are cheap structural predicates reused later.
- `TokenAnnotator` exposes the main pipeline entrypoints: `annotate()` and `calculateFormattingInformation()`. Private helpers indicate its responsibilities: split penalties, spacing decisions, forced/allowed breaks, return-type handling, and column-list analysis for initializers.

Dependencies are tight with `UnwrappedLineParser.h` and transitively `FormatToken`, `FormatStyle`, `AdditionalKeywords`, and `LangOptions`. This header is the contract that `UnwrappedLineFormatter` consumes after parser/token classification is done.

Integration role: parser builds `UnwrappedLine`; annotator upgrades it into token streams with semantic-ish formatting hints; formatter then uses those hints for line joining and optimal breaking. The destructor’s cleanup of token roles/children suggests `FormatToken` state is reused across passes and must be normalized carefully.

Risks/study notes:
- `AnnotatedLine` owns child lines manually via raw pointers; lifetime/reset behavior matters.
- Constructor rewires token links unconditionally, so stale token graph state from prior passes is intentionally overwritten.
- The FIXME in `addChildren()` notes child insertion leaves `Previous` relationships imperfect across nested children, implying downstream code relies on that historical quirk.
- `ContainsMacroCall` and `Computed` are key flags for avoiding unsafe one-line formatting and repeated recomputation.
