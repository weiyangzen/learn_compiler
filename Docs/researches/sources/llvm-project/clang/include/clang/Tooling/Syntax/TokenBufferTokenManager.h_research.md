# Research: sources/llvm-project/clang/include/clang/Tooling/Syntax/TokenBufferTokenManager.h

Source group: `group-004818-1edfd6f72e5c`
Grouped report: `Docs/researches/groups/group-004818-1edfd6f72e5c_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Syntax/TokenBufferTokenManager.h`
- Purpose: concrete `TokenManager` backed by `syntax::TokenBuffer`.
- Important symbols: constructor from `TokenBuffer`, `LangOptions`, `SourceManager`; RTTI-style `classof`; `getText`, `getToken`, `sourceManager`, `tokenBuffer`; private `lexBuffer` for synthesized buffers.
- Dependencies: `TokenManager.h`, `Tokens.h`, LLVM `StringLiteral`, `DenseMap`.
- Integration role: adapts token-buffer storage into the generic token interface expected by `syntax::Leaf` dumping, building, and mutation code; also owns extra token storage for synthesized content.
- Risks/study notes: `Key` is reinterpreted to `const syntax::Token*`, so lifetime/stability of token storage is critical. EOF text special-casing is explicitly a workaround.
