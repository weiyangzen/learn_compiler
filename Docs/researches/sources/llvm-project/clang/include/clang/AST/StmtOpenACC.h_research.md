# Research: sources/llvm-project/clang/include/clang/AST/StmtOpenACC.h

Source group: `group-004774-f7e56e24cdc0`
Grouped report: `Docs/researches/groups/group-004774-f7e56e24cdc0_research.md`

## `sources/llvm-project/clang/include/clang/AST/StmtOpenACC.h`
- Purpose: AST nodes for OpenACC statement-level constructs, with shared bases for directive kind, source range, clause storage, and optional associated statements.
- Base abstractions:
  - `OpenACCConstructStmt`: stores `OpenACCDirectiveKind`, source range, directive location, and a mutable clause list reference.
  - `OpenACCAssociatedStmtConstruct`: abstract helper for constructs that wrap a structured/associated statement.
- Concrete constructs visible:
  - Compute/loop/combined/data forms: `OpenACCComputeConstruct`, `OpenACCLoopConstruct`, `OpenACCCombinedConstruct`, `OpenACCDataConstruct`, `OpenACCHostDataConstruct`.
  - Clause-only directives: `OpenACCEnterDataConstruct`, `OpenACCExitDataConstruct`, `OpenACCInitConstruct`, `OpenACCShutdownConstruct`, `OpenACCSetConstruct`, `OpenACCUpdateConstruct`.
  - Special payload directives: `OpenACCWaitConstruct`, `OpenACCCacheConstruct`, `OpenACCAtomicConstruct`.
- Important design details:
  - Clause arrays are typically stored in `TrailingObjects` and then exposed through `setClauseList`.
  - `OpenACCLoopConstruct` records `ParentComputeConstructKind`; `Invalid` marks an orphaned loop.
  - `OpenACCWaitConstruct` stores a synthetic expression vector where slot 0 is always the optional `devnum`.
  - `OpenACCAtomicConstruct` exposes semantic decomposition helpers via `SingleStmtInfo` and `StmtInfo`.
- Dependencies: `OpenACCClause.h`, `Stmt.h`, `OpenACCKinds.h`, `SourceLocation.h`, LLVM trailing-object helpers.
- Integration role: these nodes model parsed OpenACC directives in AST form while preserving clauses, structure, and directive-kind distinctions for later semantic analysis and lowering.
- Risks:
  - Heavy reliance on trailing-storage counts and manual initialization.
  - `OpenACCWaitConstruct` has a visible constness workaround because `TrailingObjects` does not mix constness cleanly.
  - `OpenACCAssociatedStmtConstruct::classof` always returns `false`, so RTTI/classof checks must target concrete subclasses only.
- Study notes: start with the two base classes, then compare how clause-only vs associated-statement constructs specialize them; `OpenACCAtomicConstruct` is the most semantic-rich node in this header.
