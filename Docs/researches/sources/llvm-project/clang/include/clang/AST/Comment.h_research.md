# Research: sources/llvm-project/clang/include/clang/AST/Comment.h

Source group: `group-004764-6df1596cacb2`
Grouped report: `Docs/researches/groups/group-004764-6df1596cacb2_research.md`

## `sources/llvm-project/clang/include/clang/AST/Comment.h`
- Purpose: defines Clang’s structured documentation comment AST, from leaf text nodes up to `FullComment` attached to a declaration.
- Important symbols: `CommentKind` from `CommentNodes.inc`; base `Comment` with shared source location/range and packed bitfields; inline nodes like `TextComment`, `InlineCommandComment`, `HTML*TagComment`; block nodes like `ParagraphComment`, `BlockCommandComment`, `ParamCommandComment`, `TParamCommandComment`, verbatim nodes, `DeclInfo`, and `FullComment`.
- Dependencies: `CommentCommandTraits.h` for command IDs/names, AST declaration/type forward declarations for semantic attachment, LLVM `ArrayRef`/`StringRef`, and `SourceLocation`/`SourceRange`.
- Integration role: this is the central data model produced by the comment lexer/parser/sema pipeline and consumed by visitors, renderers, diagnostics, and declaration documentation queries.
- Risks: bit widths are tightly coupled to `CommandInfo::NumCommandIDBits`; `CommandMarkerKind` values are explicitly diagnostics-sensitive; several child iterators use `reinterpret_cast` over `ArrayRef` storage; whitespace state is lazily cached in mutable bits; some verbatim constructors hardcode `CMK_At` with `FIXME` source-fidelity comments.
- Study notes: source ranges are incrementally widened by setters like `setArgs`, `setParagraph`, `setAttrs`; `DeclInfo::fill()` is lazy through `FullComment::getDeclInfo()`; parameter/template-parameter references are stored unresolved first and validated later.
