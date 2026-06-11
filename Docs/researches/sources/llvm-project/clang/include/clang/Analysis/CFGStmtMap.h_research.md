# Research: sources/llvm-project/clang/include/clang/Analysis/CFGStmtMap.h

Source group: `group-004778-9df78a290a8f`
Grouped report: `Docs/researches/groups/group-004778-9df78a290a8f_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/CFGStmtMap.h`
- Purpose: maps `Stmt *` nodes back to the `CFGBlock *` that contains them.
- Important symbols: `CFGStmtMap(const CFG &, const ParentMap &)` builds the mapping; `getBlock(const Stmt *)` handles ordinary statements, terminators, `CaseStmt`, and `LabelStmt`.
- Dependencies/integration: used by analyses that need to jump from AST nodes to CFG placement; depends on both CFG and parent relationships.
- Risks/study notes: the comments clarify that terminators map to the terminator block rather than any block-level-expression placement, which matters for short-circuit expressions.
