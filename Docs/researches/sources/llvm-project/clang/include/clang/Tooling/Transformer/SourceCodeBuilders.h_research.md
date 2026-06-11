# Research: sources/llvm-project/clang/include/clang/Tooling/Transformer/SourceCodeBuilders.h

Source group: `group-004818-1edfd6f72e5c`
Grouped report: `Docs/researches/groups/group-004818-1edfd6f72e5c_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Transformer/SourceCodeBuilders.h`
- Purpose: utilities to analyze expressions and synthesize idiomatic replacement source strings.
- Important symbols: `reallyIgnoreImplicit`, `mayEverNeedParens`, `needParensAfterUnaryOperator`, `isKnownPointerLikeType`, `buildParens`, `buildDereference`, `buildAddressOf`, deprecated `buildDot`/`buildArrow`, `buildAccess`, `PLTClass`.
- Dependencies: `ASTContext`, `Expr`, type inspection.
- Integration role: supports stencil/text generation that must preserve parsing and idiomatic member access in rewritten code.
- Risks/study notes: parenthesization is conservative because target context is unknown. Pointer-like recognition is hardcoded to known library types, so behavior is heuristic and can lag new wrappers.
