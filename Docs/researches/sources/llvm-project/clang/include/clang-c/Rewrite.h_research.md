# Research: sources/llvm-project/clang/include/clang-c/Rewrite.h

Source group: `group-004761-3e51f2982bb0`
Grouped report: `Docs/researches/groups/group-004761-3e51f2982bb0_research.md`

## `sources/llvm-project/clang/include/clang-c/Rewrite.h`
Purpose: small public C API for source rewriting against a `CXTranslationUnit`.

Important symbols/configuration:
- Opaque handle: `CXRewriter`.
- Lifecycle and operations:
  - `clang_CXRewriter_create`
  - `clang_CXRewriter_insertTextBefore`
  - `clang_CXRewriter_replaceText`
  - `clang_CXRewriter_removeText`
  - `clang_CXRewriter_overwriteChangedFiles`
  - `clang_CXRewriter_writeMainFileToStdOut`
  - `clang_CXRewriter_dispose`

Dependencies:
- Depends on `CXString.h`, `ExternC.h`, `Index.h`, `Platform.h`.
- Uses `CXTranslationUnit`, `CXSourceLocation`, and `CXSourceRange` from the main C index API.

Integration role:
- Extends `libclang` beyond read-only analysis into text transformation, likely for tooling/refactoring workflows built on top of translation-unit source coordinates.

Risks:
- API is intentionally thin; no visible conflict-resolution, transaction, or encoding semantics are described here.
- `overwriteChangedFiles` writes to disk directly, so callers must treat it as side-effecting and failure-prone.
- Because edits are location/range-based, correctness depends on valid TU/source mapping and likely on edit ordering rules not described here.

Study notes:
- This is a convenience veneer, not a full refactoring framework.
- For research, pair it conceptually with `Index.h` source-location/range APIs; rewriting depends entirely on those coordinate types.
