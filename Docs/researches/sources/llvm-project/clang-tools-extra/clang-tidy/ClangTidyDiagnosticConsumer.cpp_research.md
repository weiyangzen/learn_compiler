# Research: sources/llvm-project/clang-tools-extra/clang-tidy/ClangTidyDiagnosticConsumer.cpp

## Purpose
`ClangTidyDiagnosticConsumer.cpp` converts Clang diagnostics into source-manager-independent `ClangTidyError` records, filters/suppresses diagnostics, deduplicates aliases, and removes incompatible fixes.

## Important APIs/Data Structures
Important pieces are `ClangTidyDiagnosticRenderer`, `ClangTidyError`, `ClangTidyContext` methods, `ClangTidyDiagnosticConsumer`, `getFixIt()`, `LessClangTidyError`, and replacement-overlap sweep logic in `removeIncompatibleErrors()`. The context manages current options, glob filters, file-extension sets, stats, profiling flags, diagnostic-ID-to-check-name mappings, NOLINT handling, and option collection.

## Control Flow
`HandleDiagnostic()` ignores notes following suppressed diagnostics, asks `NoLintDirectiveHandler` about suppression, creates or appends `ClangTidyError` objects, optionally forwards diagnostics to an external engine, renders messages/ranges/fixes through `ClangTidyDiagnosticRenderer`, and updates user-code/line filters. `take()` finalizes the last error, stable-sorts and uniques diagnostics, merges duplicate alias-check diagnostics, and clears overlapping fixes. Context setup flows through `setCurrentFile()`, which computes file-specific options and glob filters.

## Dependencies
This implementation depends on Clang diagnostics, source management, lexing, AST diagnostic formatting, tooling `Diagnostic`/`Replacement`, LLVM regex/maps/bit vectors, `GlobList`, `NoLintDirectiveHandler`, and `ClangTidyOptions`.

## Integration Points
It is the diagnostic hub between checks, compiler diagnostics, clangd-like embedders, and final reporting in `ClangTidy.cpp`. Header filters, line filters, warning-as-error filters, NOLINT suppression, system-header policy, and alias checker behavior all converge here.

## Risks
Filtering state is accumulated per diagnostic and finalized when the next primary diagnostic arrives. Fix compatibility is file/offset based and may clear fixes rather than resolving semantically. Alias diagnostics with different fixes drop the fix and add a note. Locations in macros, system headers, or virtual buffers require special-case handling and can affect whether diagnostics are shown.

## Test/Build Signals
Test signals include correct stats counters, NOLINT suppression including notes, line/header/system filtering, warning-as-error promotion, replacement conflict notes, duplicate alias merging, external diagnostic forwarding, and deterministic sorted output.

