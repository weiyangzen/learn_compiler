# Research: sources/llvm-project/clang/lib/Format/ObjCPropertyAttributeOrderFixer.cpp

Source group: `group-004910-b8d072137b44`
Grouped report: `Docs/researches/groups/group-004910-b8d072137b44_research.md`

## `sources/llvm-project/clang/lib/Format/ObjCPropertyAttributeOrderFixer.cpp`
Purpose: token-analyzer pass that canonicalizes attribute ordering inside Objective-C `@property(...)` declarations.

Important symbols/configuration:
- Constructor builds `SortOrderMap` from `Style.ObjCPropertyAttributeOrder`.
- `ObjCPropertyEntry` stores `Attribute` plus optional `Value` for forms like `getter=foo`.
- `sortPropertyAttributes(...)`:
  - scans tokens between parens,
  - accepts identifiers and `class`,
  - removes duplicates,
  - preserves unknown attributes by assigning them trailing order via `try_emplace`,
  - emits replacement over full attribute span.
- `analyzeObjCPropertyDecl(...)` locates `@property` and matching parens.
- `analyze(...)` visits affected `LT_ObjCProperty` lines and acts on the first `TT_ObjCProperty` token.

Dependencies:
- `TokenAnalyzer`, `FormatToken`, `FormatTokenLexer` keyword table, `AnnotatedLine`.
- Style option `ObjCPropertyAttributeOrder`.

Integration role:
- Style-driven cleanup pass after lines/tokens are identified as Objective-C property declarations.

Risks:
- Bails out on unexpected token shapes instead of partially fixing.
- Duplicate removal is unconditional once encountered.
- Ordering of unknown attributes depends on encounter order after known style entries.

Study notes:
- This pass is intentionally conservative and textual.
- Matching uses token classification done earlier (`TT_ObjCProperty`, `LT_ObjCProperty`), so it depends on upstream annotation quality.
