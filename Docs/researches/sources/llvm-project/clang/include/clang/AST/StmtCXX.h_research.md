# Research: sources/llvm-project/clang/include/clang/AST/StmtCXX.h

Source group: `group-004774-f7e56e24cdc0`
Grouped report: `Docs/researches/groups/group-004774-f7e56e24cdc0_research.md`

## `sources/llvm-project/clang/include/clang/AST/StmtCXX.h`
- Purpose: C++-specific statement AST nodes layered on top of `Stmt.h`, including try/catch, range-for, MSVC-dependent existence checks, and coroutine statements.
- Important symbols:
  - Exception handling: `CXXCatchStmt`, `CXXTryStmt`.
  - Range-for: `CXXForRangeStmt`, which stores both original syntactic pieces and desugared helper statements (`Range`, `Begin`, `End`, `Cond`, `Inc`, `LoopVar`).
  - MS extension: `MSDependentExistsStmt`.
  - Coroutines: `CoroutineBodyStmt` and `CoreturnStmt`.
- Dependencies: `DeclarationName.h`, `Expr.h`, `NestedNameSpecifier.h`, `Stmt.h`.
- Integration role:
  - `CXXForRangeStmt` bridges parsed syntax and sema-desugared loop machinery.
  - `CoroutineBodyStmt` is a semantic wrapper around the user body plus synthesized promise/suspend/allocate/deallocate/return scaffolding.
- Risks:
  - `CXXForRangeStmt` is only partially desugared, so consumers must distinguish user-facing nodes from sema-generated helper nodes.
  - `CoroutineBodyStmt` packs many synthetic substatements in fixed slots; misuse of slot ordering would break later passes.
  - `CoreturnStmt` separates operand from “promise call”; analyses looking only at surface syntax can miss coroutine semantics.
- Study notes: for coroutines, read slot names in `CoroutineBodyStmt::SubStmt` as the execution model summary; it is the most information-dense part of this header.
