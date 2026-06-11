# Research: sources/llvm-project/clang/lib/Format/UnwrappedLineFormatter.h

Source group: `group-004913-4aa1b15abea7`
Grouped report: `Docs/researches/groups/group-004913-4aa1b15abea7_research.md`

## `sources/llvm-project/clang/lib/Format/UnwrappedLineFormatter.h`

Small interface header for the formatter stage. It declares `UnwrappedLineFormatter`, which formats a vector of `AnnotatedLine*` and returns an accumulated penalty, with optional dry-run mode, indentation offsets, and start-column controls.

Important symbols:
- `format(...)` is the public entrypoint; the parameter set shows this class serves both real formatting and speculative formatting of nested blocks.
- `formatFirstToken(...)` handles line-leading whitespace/newline insertion.
- `getColumnLimit(...)` adjusts effective width for continued PP directives.
- `PenaltyCache` memoizes dry-run penalty results by `(AnnotatedLine vector pointer, additional indent)`.

Dependencies are minimal but important: `ContinuationIndenter.h`, plus forward-declared `WhitespaceManager`. Constructor wiring shows the formatter needs `FormatStyle`, `AdditionalKeywords`, `SourceManager`, and mutable `FormattingAttemptStatus`.

Integration role: this is the orchestrator object used by higher-level formatting code and recursively by nested block formatting. The cache suggests nested dry-run evaluations are common and performance-sensitive.

Risks/study notes:
- Cache key uses container address plus indent, so correctness assumes stable `Lines` storage during formatting.
- The class is stateful via `PenaltyCache` and the injected collaborators; not just a pure algorithm wrapper.
- `FormattingAttemptStatus` is only passed in, so callers likely use it to detect incomplete formatting when parser/annotator mark lines invalid.
