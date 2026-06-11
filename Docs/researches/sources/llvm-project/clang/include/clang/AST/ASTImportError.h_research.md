# Research: sources/llvm-project/clang/include/clang/AST/ASTImportError.h

Source group: `group-004762-91e7f7fbcf50`
Grouped report: `Docs/researches/groups/group-004762-91e7f7fbcf50_research.md`

## `sources/llvm-project/clang/include/clang/AST/ASTImportError.h`
- Purpose: defines a typed LLVM `ErrorInfo` payload for AST import failures.
- Important symbols: `ASTImportError`, `ErrorKind` with `NameConflict`, `UnsupportedConstruct`, `Unknown`, plus `toString`, `log`, and `convertToErrorCode`.
- Dependencies: `llvm/Support/Error.h`.
- Integration role: error transport object for AST importer code, allowing structured failure propagation through LLVM’s `Error` APIs.
- Visible risks: the error taxonomy is intentionally small; many distinct import failures may collapse into `Unknown` unless extended elsewhere.
- Study notes: this file is interface-only; actual text/error-code mapping behavior is defined out of line.
