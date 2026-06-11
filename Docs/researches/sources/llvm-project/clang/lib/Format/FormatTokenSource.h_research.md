# Research: sources/llvm-project/clang/lib/Format/FormatTokenSource.h

Source group: `group-004910-b8d072137b44`
Grouped report: `Docs/researches/groups/group-004910-b8d072137b44_research.md`

## `sources/llvm-project/clang/lib/Format/FormatTokenSource.h`
Purpose: defines an abstract navigable token-stream interface and two implementations used by parsing/macro workflows.

Important symbols/configuration:
- `FormatTokenSource`: abstract API for `getNextToken`, `getPreviousToken`, `peekNextToken`, `isEOF`, position save/restore, and `insertTokens`.
- `IndexedTokenSource`: array-backed stream with `Jumps` map to splice inserted token sequences into traversal.
- `ScopedMacroState`: temporary wrapper used while parsing macro bodies; synthesizes EOF at logical newline boundaries inside macros.

Dependencies:
- `UnwrappedLineParser.h` for parser-facing token/line types.
- `continuesLineComment()` from `FormatToken.h`.

Integration role:
- Decouples parser logic from concrete token storage.
- `insertTokens()` is key for macro expansion: expanded token streams can be injected without rebuilding the whole token array.
- `ScopedMacroState` preserves preprocessor/macro parsing semantics by ending at newline instead of physical file EOF.

Risks:
- `insertTokens()` requires inserted sequence to end with EOF sentinel; misuse breaks traversal.
- `getPreviousToken()` has caveat after insertion.
- `ScopedMacroState` newline-based EOF detection is heuristic and depends on line-comment continuation logic.

Study notes:
- `IndexedTokenSource` is the practical implementation to understand first.
- The `Jumps` map is the core mechanism that makes stream insertion cheap.
