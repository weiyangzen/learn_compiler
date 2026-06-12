# Research: sources/llvm-project/flang/include/flang/Frontend/TextDiagnosticPrinter.h

## Purpose
This header declares Flang's immediate-print diagnostic consumer. It prints diagnostics to a stream, with optional pretty formatting, colors, bolding, and prefixes.

## Important APIs/Data Structures
`TextDiagnosticPrinter` derives from `clang::DiagnosticConsumer` and stores a target `raw_ostream`, diagnostic options, and an optional prefix string. It implements `HandleDiagnostic()` and provides `setPrefix()` plus `printLocForRemarks()` for remark location formatting.

## Control Flow
The diagnostics engine calls `HandleDiagnostic()` when a diagnostic is generated. The printer formats the diagnostic according to `DiagnosticOptions`, writes to its stream, and can prefix messages. Remark location handling can rewrite or augment diagnostic message text via `printLocForRemarks()`.

## Dependencies
The header depends on Clang diagnostics/options, LLVM intrusive ref-count pointers, raw streams, and Flang `TextDiagnostic`. It aliases `llvm::IntrusiveRefCntPtr` and `llvm::raw_ostream` in the enclosing context.

## Integration Points
`CompilerInstance::createDiagnostics()` uses this consumer as the default text output path when no custom diagnostic consumer is supplied. Driver/frontend errors flow through this class to stderr or configured streams.

## Risks
The printer owns references to the stream and diagnostic options, so their lifetimes must exceed the consumer. Formatting behavior is simpler than Clang's full diagnostic printer. Prefix handling must not interfere with diagnostics expected by tests.

## Test/Build Signals
Tests should cover default diagnostic output, color options, prefixes, remark location formatting, and integration with `CompilerInstance` diagnostics creation.
