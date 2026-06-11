# Research: sources/llvm-project/clang/lib/Format/ContinuationIndenter.h

Source group: `group-004908-8da2ce91e531`
Grouped report: `Docs/researches/groups/group-004908-8da2ce91e531_research.md`

## `sources/llvm-project/clang/lib/Format/ContinuationIndenter.h`
- Purpose: declares the continuation indentation engine and its state structures used during search over formatting possibilities.
- Important declarations: `RawStringFormatStyleManager` maps raw-string delimiters/enclosing functions to `FormatStyle`; `IndentationAndAlignment` distinguishes absolute indentation from the column a line is aligned relative to; `ContinuationIndenter` exposes `getInitialState`, `canBreak`, `mustBreak`, `addTokenToState`, and `getColumnLimit`.
- State model: `ParenState` tracks per-scope alignment and wrap policy such as `Indent`, `LastSpace`, `NestedBlockIndent`, `BreakBeforeClosing*`, `AvoidBinPacking`, ObjC selector alignment, conditional-expression state, operator unindent, and builder-chain state. `LineState` tracks current column, next token, stack of `ParenState`, current string-literal context, and memoization comparison behavior.
- Dependencies: `Encoding.h`, `FormatToken.h`, forward declarations for `AnnotatedLine`, `BreakableToken`, `SourceManager`, `WhitespaceManager`, and LLVM containers/regex via included headers.
- Integration role: this header defines the search-state contract used by the formatter’s line-breaking algorithm; `LineState`/`ParenState` are the key memoizable units for exploring alternative layouts.
- Risks/study notes: numerous packed booleans and ordering operators make comparison semantics important for memoization/pruning. `IgnoreStackForComparison` is an explicit heuristic escape hatch, so optimality is intentionally traded for performance in deep cases.
