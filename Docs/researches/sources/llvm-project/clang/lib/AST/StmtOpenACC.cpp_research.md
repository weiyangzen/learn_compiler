# Research: sources/llvm-project/clang/lib/AST/StmtOpenACC.cpp

Source group: `group-004838-3e6c8a2cf7d0`
Grouped report: `Docs/researches/groups/group-004838-3e6c8a2cf7d0_research.md`

## `sources/llvm-project/clang/lib/AST/StmtOpenACC.cpp`
- Purpose: implements AST node construction for OpenACC statement/directive classes declared in `StmtOpenACC.h`, plus local helpers that classify `atomic` associated statements into OpenACC semantic forms.
- Important symbols:
  - `Create`/`CreateEmpty` pairs for each construct (`OpenACCComputeConstruct`, `OpenACCLoopConstruct`, `OpenACCDataConstruct`, `OpenACCWaitConstruct`, `OpenACCAtomicConstruct`, `OpenACCCacheConstruct`, etc.) allocate from `ASTContext` and populate trailing storage for clauses/expressions.
  - `OpenACCLoopConstruct` stores `ParentComputeConstructKind` and asserts its associated stmt is either `ForStmt`, `CXXForRangeStmt`, or `nullptr`.
  - `getBinaryAssignOpArgs`, `getUnaryOpArgs`, `getReadStmtInfo`, `getWriteStmtInfo`, `getUpdateStmtInfo`, `getCaptureStmtInfo` implement structural decomposition of atomic statements into `SingleStmtInfo` / `StmtInfo`.
  - `OpenACCAtomicConstruct::getAssociatedStmtInfo()` re-derives normalized atomic shape from the associated AST, keyed by `OpenACCAtomicKind`.
- Dependencies/configuration: uses `ASTContext` bump allocation, `ArrayRef`, LLVM trailing-objects sizing helpers, `BinaryOperator`, `UnaryOperator`, `CXXOperatorCallExpr`, `ForStmt`, `CXXForRangeStmt`, and `SourceLocation`. No external configuration logic is present here.
- Integration role: this is the AST-side construction layer that Sema/parser code can call after validating syntax/semantics. The atomic-analysis helpers preserve a normalized view of OpenACC atomic forms for later consumers such as printing, semantic queries, or codegen.
- Risks:
  - Much of the atomic logic assumes prior Sema validation; several paths dereference optionals after pattern matching without local fallback, so malformed ASTs would trip asserts or UB rather than recover.
  - `OpenACCLoopConstruct` explicitly accepts `nullptr` loops for error fidelity, so downstream consumers must tolerate incomplete nodes.
  - Correct trailing-object sizing is manual; clause/expression count mismatches would corrupt layout.
- Study notes: the most nontrivial part is the atomic decomposition logic, especially single-statement `capture` handling and postfix-vs-prefix ordering. Compare this file with the printer’s OpenACC visitors to see which stored fields are user-visible (`wait`, `atomic`, `cache`).
