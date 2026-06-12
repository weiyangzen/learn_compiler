# Research: sources/llvm-project/flang/include/flang/Optimizer/Builder/Todo.h

## Purpose

`Todo.h` provides fatal-error macros used to mark unimplemented lowering or optimizer features. It standardizes how Flang reports "not yet implemented" cases, with or without MLIR source locations.

## Important APIs and Data Structures

The file defines `TODO`, `TODO_TRACE`, `TODO_NOLOC`, and `TODO_NOLOC_TRACE` helper macros plus internal `TODO_DEFN` and `TODO_NOLOCDEFN`. Location-aware macros call `fir::emitFatalError`; no-location variants call `llvm::report_fatal_error`. `GEN_TRACE` is `true` in debug builds and `false` under `NDEBUG`.

## Control Flow

When a macro is expanded, it formats the current C++ file and line with the supplied message, reports a fatal error, and terminates. Trace-producing variants are intended to include a backtrace in debug builds.

## Dependencies

Dependencies are `flang/Optimizer/Support/FatalError.h`, LLVM fatal-error support, `raw_ostream`, and the C standard library. The macros depend on preprocessor stringification and `__FILE__`/`__LINE__`.

## Integration Points

Lowering and optimizer code can include this header to leave explicit hard stops for unsupported Fortran features. It integrates with MLIR diagnostic location handling through `fir::emitFatalError`.

## Risks

These macros intentionally abort compilation and should not remain on reachable production paths for supported features. `TODO_NOLOC_TRACE` references `GENTRACE`, while the file defines `GEN_TRACE`; that spelling would be a build risk if the macro is used. Message quality matters because these are user-facing compiler failures.

## Test/Build Signals

Build signals include successful preprocessing of every macro used by clients. Test signals include negative lowering tests that assert useful fatal diagnostics for unsupported features and debug/non-debug behavior for trace emission.
