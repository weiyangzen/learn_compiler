# Research: sources/llvm-project/clang/include/clang/Tooling/Syntax/BuildTree.h

Source group: `group-004818-1edfd6f72e5c`
Grouped report: `Docs/researches/groups/group-004818-1edfd6f72e5c_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Syntax/BuildTree.h`
- Purpose: public construction/synthesis API for clang’s experimental concrete syntax tree.
- Important symbols: `buildSyntaxTree`, `createLeaf` overloads, `createTree`, `createEmptyStatement`, `deepCopyExpandingMacros`.
- Dependencies: requires `ASTContext`, `TokenBufferTokenManager`, `Nodes.h`, and `Tree.h`; token synthesis depends on `tok::TokenKind` and token spelling management.
- Integration role: bridge from AST plus token buffer into mutable syntax tree nodes allocated in `Arena`; also provides factory helpers for synthesized nodes not backed by original source.
- Risks/study notes: copied nodes are explicitly detached and non-original; macro-expansion handling is central enough to get a dedicated deep-copy API, suggesting ordinary mutation/rewrite paths are sensitive to macro-backed source.
