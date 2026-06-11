# Research: sources/llvm-project/clang/include/clang/AST/AST.h

Source group: `group-004762-91e7f7fbcf50`
Grouped report: `Docs/researches/groups/group-004762-91e7f7fbcf50_research.md`

## `sources/llvm-project/clang/include/clang/AST/AST.h`
- Purpose: umbrella include that re-exports the main Clang AST surface.
- Important symbols: none of its own; it includes `ASTContext`, `Decl*`, `Expr*`, `StmtVisitor`, and `Type`.
- Dependencies: direct header aggregation only.
- Integration role: convenience include for users that want most AST interfaces without selecting individual headers.
- Risks: broad include footprint can increase compile time and transitive dependency exposure.
- Study notes: not a logic file; use it to understand top-level AST module boundaries.
