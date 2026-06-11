# Research: sources/llvm-project/clang/lib/AST/StmtPrinter.cpp

Source group: `group-004838-3e6c8a2cf7d0`
Grouped report: `Docs/researches/groups/group-004838-3e6c8a2cf7d0_research.md`

## `sources/llvm-project/clang/lib/AST/StmtPrinter.cpp`
- Purpose: defines `Stmt::printPretty`, `dumpPretty`, and JSON-print support by implementing a large `StmtPrinter` visitor for statements, expressions, OpenMP directives, and OpenACC constructs.
- Important symbols:
  - `StmtPrinter` holds `raw_ostream`, indentation state, `PrinterHelper`, `PrintingPolicy`, newline string, and optional `ASTContext`.
  - Core helpers: `PrintStmt`, `PrintControlledStmt`, `PrintRawCompoundStmt`, `PrintRawIfStmt`, `PrintCallArgs`, `PrintOMPExecutableDirective`, `PrintOpenACCClauseList`, `PrintOpenACCConstruct`.
  - `PrintFPPragmas` emits floating-point pragma state stored on `CompoundStmt`.
  - `printExprAsWritten` uses `Lexer::getSourceText` when policy requests original literal spelling.
  - OpenMP printing is mostly uniform: print pragma keyword text, then clause list via `OMPClausePrinter`, then optionally the associated stmt.
  - OpenACC printing mirrors the AST fields directly, including `wait(devnum: ... : queues: ...)`, `atomic` kind spelling, and `cache(readonly: ...)`.
- Dependencies/configuration: pulls in a broad slice of Clang AST/Basic/Lexer headers, clause printers for OpenMP/OpenACC, `PrintingPolicy`, `PrinterHelper`, `JsonFormat`, and `ASTContext`/`LangOptions` for version-sensitive or source-sensitive output.
- Integration role: this is the primary human-readable rendering path for AST nodes used by dumps, diagnostics, debug output, and JSON serialization of pretty-printed text. It is also the visible consumer of many fields populated by `StmtOpenMP.cpp` and `StmtOpenACC.cpp`.
- Risks:
  - Output is not fully round-trippable; several nodes are deliberately lossy or placeholder-based (`MSAsmStmt` FIXME, `EmbedExpr` FIXME, `ObjCAtCatchStmt` todo text, `CXXReflectExpr` hard assert).
  - Correct OpenMP spelling can depend on `Context->getLangOpts().OpenMP`; without context it falls back to `llvm::omp::FallbackVersion`.
  - Policy flags materially change output (`ConstantsAsWritten`, `SuppressImplicitBase`, `SuppressLambdaBody`, `CleanUglifiedParameters`), so printer consumers must choose policy carefully.
- Study notes: for directive research, the key bridge is that printer behavior is almost entirely structural: if a field is set in the AST constructors, it becomes visible here. The OpenMP/OpenACC visitors are concise entry points for mapping AST node classes back to pragma spellings.
