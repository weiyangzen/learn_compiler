# Research: sources/llvm-project/clang-tools-extra/clang-tidy/ClangTidyDiagnosticConsumer.h

## Purpose
`ClangTidyDiagnosticConsumer.h` declares the diagnostic data model, clang-tidy context, and diagnostic consumer used to collect and filter clang-tidy output.

## Important APIs/Data Structures
Key types are `ClangTidyError`, `ClangTidyStats`, `ClangTidyContext`, and `ClangTidyDiagnosticConsumer`. Important APIs include `ClangTidyContext::diag()`, `configurationDiag()`, `shouldSuppressDiagnostic()`, `setCurrentFile()`, option/global-option getters, profiling setters, `isCheckEnabled()`, `treatAsError()`, `getCheckName()`, `getFixIt()`, `HandleDiagnostic()`, `BeginSourceFile()`, `EndSourceFile()`, and `take()`.

## Control Flow
A run installs a `DiagnosticsEngine` into `ClangTidyContext`, sets the current file/build directory/AST context per translation unit, then routes all diagnostics through `ClangTidyDiagnosticConsumer`. The consumer records diagnostics until `take()` returns the finalized vector.

## Dependencies
The header depends on options, profiling, file extension sets, NOLINT handling, Clang diagnostics/tooling diagnostics, LLVM regex/maps/string sets, and source/AST forward declarations.

## Integration Points
This is consumed by `ClangTidy.cpp`, `ClangTidyCheck`, checks that need context behavior, and tools such as clangd that want compatible NOLINT suppression semantics.

## Risks
The context owns option/filter state but not the diagnostic engine. `setDiagnosticsEngine()` is required after construction. `shouldSuppressDiagnostic()` handles individual diagnostics, while note suppression around suppressed primaries remains caller state in the consumer.

## Test/Build Signals
Build signals are successful linkage with the implementation and diagnostics engine setup. Runtime tests should observe captured `ClangTidyError` records, suppression counters, profiling storage parameters, and correct check-name mapping for custom and compiler diagnostics.

