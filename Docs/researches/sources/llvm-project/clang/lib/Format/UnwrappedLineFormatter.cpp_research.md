# Research: sources/llvm-project/clang/lib/Format/UnwrappedLineFormatter.cpp

Source group: `group-004913-4aa1b15abea7`
Grouped report: `Docs/researches/groups/group-004913-4aa1b15abea7_research.md`

## `sources/llvm-project/clang/lib/Format/UnwrappedLineFormatter.cpp`

Implements the main formatting engine that takes `AnnotatedLine`s plus annotation metadata and produces whitespace/layout decisions. It combines indentation tracking, optional line merging, and per-line formatting strategies ranging from “keep existing breaks” to a Dijkstra-style optimal line-break search.

Important symbols and subsystems:
- `LevelIndentTracker` computes indentation per nesting level, including special handling for PP directives, access modifiers, goto labels, and continuation lines.
- `LineJoiner` opportunistically merges adjacent unwrapped lines based on `FormatStyle` knobs (`AllowShortFunctionsOnASingleLine`, compact namespaces, short blocks/case labels/PP directives, etc.).
- `markFinalized()` is macro-aware: expanded macro arguments are deliberately reset for a later unexpanded formatting pass instead of being finalized immediately.
- `LineFormatter` is the common base for three strategies:
  - `NoColumnLimitLineFormatter`
  - `NoLineBreakFormatter`
  - `OptimizingLineFormatter`
- `OptimizingLineFormatter::analyzeSolutionSpace()` is the core search: it explores `LineState` nodes with penalties, bounded by large state-count cutoffs.

Dependencies include `UnwrappedLineFormatter.h`, `FormatToken.h`, `NamespaceEndCommentsFixer.h`, `WhitespaceManager.h`, LLVM debug support, and many token/line properties set earlier by parsing/annotation. It relies heavily on `ContinuationIndenter` APIs (`mustBreak`, `canBreak`, `addTokenToState`, `getInitialState`).

Integration role:
- This is the bridge from annotated structure to actual whitespace edits.
- `UnwrappedLineFormatter::format()` decides line-by-line whether to leave lines untouched, adjust indentation only, join lines, or run one of the line formatters.
- `formatFirstToken()` and `computeNewlines()` centralize leading newline/indent policy, including namespace empty-line policy, access-specifier spacing, PP indentation, and EOF behavior.

Risks/study notes:
- Behavior is style-driven and highly branchy; regressions tend to come from interactions between short-line merging and brace-wrapping flags.
- Macro expansion handling is subtle: formatting happens once on expanded tokens and again on reconstructed unexpanded arguments.
- Search complexity is explicitly guarded (`25,000,000` / `50,000` thresholds), so pathological lines may fall back imperfectly rather than exhaustively.
- `LineJoiner` mutates `Level` when compacting namespaces, so later indentation logic depends on those in-place adjustments.
