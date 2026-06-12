# Research: sources/llvm-project/clang-tools-extra/clangd/Diagnostics.cpp

## Purpose
Implements clangd diagnostic collection, normalization, filtering, fix-it extraction, note grouping, LSP conversion, and documentation-link generation.

## Important APIs and Data Structures
Implements stream operators for diagnostics/fixes, `toDiag()`, `toLSPDiags()`, `getSeverity()`, `StoreDiags`, `normalizeSuppressedCode()`, and `getDiagnosticDocURI()`. Internal helpers compute diagnostic names from clang tables, ranges from clang locations/ranges/fix-its, tags for deprecated/unnecessary diagnostics, and user-facing messages.

## Control Flow
`StoreDiags::HandleDiagnostic()` filters diagnostics from foreign source managers, applies config suppression and level adjustment, handles invalid-location command-line errors, fills location/non-location fields, attaches clang fix-its or module-provided fixes, and stores notes under the pending diagnostic. `flushLastDiag()` drops ignored diagnostics, moves some header errors to main-file include/template sites, deduplicates repeated included errors, and emits only diagnostics mentioning the main file. `take()` finalizes source/name fields, strips clang-tidy check suffixes from messages, sets tags, and deduplicates clang-tidy diagnostics.

## Dependencies
Uses clang diagnostic tables, source management, lexer/token APIs, clang-tidy context, clangd `Config`, `Compiler`, `Protocol`, `SourceCode`, and logging.

## Integration Points
Central path from clang diagnostics to `textDocument/publishDiagnostics` and code-action fix storage. Feature modules can adjust diagnostics via callbacks and opaque data.

## Risks
Macro fix-its are intentionally conservative; unsupported macro edits are dropped. Stale preamble locations can be out of bounds. Moving header errors to main-file ranges changes apparent source locations. Suppression must run before level adjustment to preserve user expectations.

## Test and Build Signals
Tests should cover note/fix grouping, header-error relocation, command-line errors, clang-tidy cleanup/deduplication, related locations, diagnostic tags, suppressions, documentation URIs, and macro fix-it rejection.
