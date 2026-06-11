# Research: sources/llvm-project/clang/lib/AST/StmtCXX.cpp

Source group: `group-004837-a595f9c8af20`
Grouped report: `Docs/researches/groups/group-004837-a595f9c8af20_research.md`

## `sources/llvm-project/clang/lib/AST/StmtCXX.cpp`
- Purpose: constructors and small helpers for C++-specific statement nodes.
- Important symbols:
  - `CXXCatchStmt::getCaughtType`: derives catch parameter type from `ExceptionDecl`.
  - `CXXTryStmt::Create` and constructor: trailing-storage layout for try block + handlers.
  - `CXXForRangeStmt`: stores desugared range-for lowering pieces and exposes `getRangeInit` / `getLoopVariable`.
  - `CoroutineBodyStmt::Create` and constructor: allocates and stores all coroutine lowering substatements plus per-parameter move statements.
- Dependencies:
  - Uses `StmtCXX.h` and `ASTContext` allocator patterns.
- Integration role:
  - Provides the storage construction for parser/sema-generated C++ statement nodes, especially lowered range-for and coroutine bodies that later analyses/codegen consume.
- Risks:
  - Coroutine body layout is index-driven (`SubStmt` enum plus param-move suffix); off-by-one changes would be expensive to debug.
  - `getRangeInit` assumes the range decl stmt contains a single `VarDecl`.
- Study notes:
  - This file is intentionally small; the interesting part is how it packs desugared/lowered C++ constructs into stable AST node storage.
