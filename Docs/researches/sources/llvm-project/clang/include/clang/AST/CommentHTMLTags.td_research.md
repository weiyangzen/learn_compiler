# Research: sources/llvm-project/clang/include/clang/AST/CommentHTMLTags.td

Source group: `group-004764-6df1596cacb2`
Grouped report: `Docs/researches/groups/group-004764-6df1596cacb2_research.md`

## `sources/llvm-project/clang/include/clang/AST/CommentHTMLTags.td`
- Purpose: TableGen definitions for supported HTML tags in comments and basic attribute safety metadata.
- Important symbols: `Tag` with `EndTagOptional` / `EndTagForbidden`; supported tags like `p`, `br`, `img`, `table`, `details`; `Attribute` and `EventHandlerContentAttribute` with `IsSafeToPassThrough`.
- Dependencies: intended for generated tag/property tables used by parser/sema/rendering/sanitization code.
- Integration role: central declarative policy for which inline HTML constructs are recognized and how closing-tag rules and attribute pass-through are interpreted.
- Risks: the file itself warns the current model is a denylist-shaped design and should ideally become an allowlist; that matters for untrusted input handling.
- Study notes: optional/forbidden end-tag flags encode HTML validation expectations, not just pretty-printing.
