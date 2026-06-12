# Research: sources/llvm-project/clang-tools-extra/clangd/Diagnostics.h

## Purpose
Declares clangd's diagnostic model, diagnostic collection consumer, and conversion hooks from clang/LLVM diagnostics to LSP diagnostics.

## Important APIs and Data Structures
`ClangdDiagnosticOptions` controls LSP output details. `DiagBase` stores message, file, range, severity, category, ID, and opaque module data. `Fix`, `Note`, and `Diag` model fix-its, attached notes, and top-level diagnostics with source classification. `StoreDiags` is a `DiagnosticConsumer` that collects clang diagnostics into `Diag` objects. Utility APIs include `toDiag()`, `toLSPDiags()`, `getSeverity()`, `getDiagnosticDocURI()`, and `normalizeSuppressedCode()`.

## Control Flow
`StoreDiags` is installed during source-file processing, receives diagnostics through `HandleDiagnostic()`, groups notes/fixes under the current main diagnostic, and returns finalized diagnostics through `take()`.

## Dependencies
Depends on `Protocol.h`, clang diagnostics/source APIs, LLVM JSON/source-manager utilities, and optional clang-tidy context integration.

## Integration Points
Connects parser/sema/clang-tidy diagnostics to clangd LSP publishing and code-action fix generation. Feature modules can append `OpaqueData` and use diagnostic callbacks.

## Risks
Consumers must respect main-file filtering and note grouping semantics. Fix edits must be non-empty and valid LSP text edits. Diagnostic IDs may be clang, clang-tidy, clangd, or config-specific, affecting suppression and documentation links.

## Test and Build Signals
Tests should cover LSP serialization options, related locations, severity mapping, fix embedding, diagnostic source/name assignment, suppression normalization, and clang-tidy naming cleanup.
