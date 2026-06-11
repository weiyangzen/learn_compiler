# Research: sources/llvm-project/clang/lib/AST/Stmt.cpp

Source group: `group-004837-a595f9c8af20`
Grouped report: `Docs/researches/groups/group-004837-a595f9c8af20_research.md`

## `sources/llvm-project/clang/lib/AST/Stmt.cpp`
- Purpose: implementation hub for core `Stmt` behavior plus many concrete statement node constructors, allocation helpers, traversal, source-range dispatch, inline asm utilities, and selected control-statement helpers.
- Important symbols:
  - `getStmtInfoTableEntry`, `Stmt::PrintStats`, `Stmt::EnableStatistics`: runtime stmt-class stats table built from `StmtNodes.inc`.
  - Static assertions over `StmtNodes.inc`: enforce non-polymorphic and trivially-destructible AST node constraints.
  - `Stmt::children`, `getSourceRange`, `getBeginLoc`, `getEndLoc`: central class-switch dispatch.
  - Container stripping helpers: `IgnoreContainers`, `stripLabelLikeStatements`.
  - `CompoundStmt::Create/CreateEmpty`, `AttributedStmt::Create/CreateEmpty`, and many `Create`/`CreateEmpty` methods for concrete stmt nodes using AST allocator + trailing storage.
  - `AsmStmt`, `GCCAsmStmt`, `MSAsmStmt`: constraint helpers, asm-string parsing/rewrite, operand lookup.
  - Control-statement utilities: condition-variable storage for `IfStmt`, `ForStmt`, `SwitchStmt`, `WhileStmt`; `IfStmt::getNondiscardedCase`; `CapturedStmt` storage/layout helpers.
- Configuration and dependencies:
  - Depends broadly on AST node headers, source locations, target info, tokens, and LLVM support utilities.
  - Includes target-sensitive inline-asm behavior through `TargetInfo::handleAsmEscapedChar`, register validation, and asm dialect normalization.
- Integration role:
  - This is foundational AST runtime machinery: allocation shape, traversal, source ranges, statistics, and representation of many concrete statements live here.
  - Inline asm handling bridges parser/sema AST nodes with backend-oriented asm string forms.
- Risks:
  - Many nodes rely on exact trailing-object sizing; mismatches would corrupt AST memory.
  - Source range dispatch depends on every node implementing the expected APIs; the compile-time checks reduce but do not eliminate maintenance hazards.
  - Asm parsing/rewrite is delicate: operand numbering, symbolic names, source mapping, and escape handling must stay synchronized with Sema/backend expectations.
- Study notes:
  - Read in layers: first generic `Stmt` dispatch and invariants, then node-specific allocation patterns, then asm support, then specialized control/capture nodes.
