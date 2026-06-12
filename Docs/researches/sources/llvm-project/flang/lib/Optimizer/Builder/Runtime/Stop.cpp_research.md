# Research: sources/llvm-project/flang/lib/Optimizer/Builder/Runtime/Stop.cpp

## Purpose

`Stop.cpp` emits runtime calls for process termination and fatal user error reporting. It supports `EXIT`, `ABORT`, and runtime fatal diagnostics with source location information.

## Important APIs and Data Structures

- `fir::runtime::genExit` emits a call to `Exit` with a status value.
- `fir::runtime::genAbort` emits a call to `Abort` with no arguments.
- `fir::runtime::genReportFatalUserError` creates a null-terminated string literal and calls `ReportFatalUserError` with message, source file, and source line.
- Important data structures are runtime `FuncOp` declarations, FIR string literal bases, and location-derived diagnostic values.

## Control Flow

Each helper resolves the target runtime function and emits a `fir.call`. Fatal user errors additionally create a string literal, convert the MLIR location to filename and line number using the runtime signature's expected line type, adapts arguments, and calls the runtime.

## Dependencies

The file depends on `Stop.h`, box value helpers, `FIRBuilder.h`, `RTBuilder.h`, and runtime declarations from `flang/Runtime/stop.h`.

## Integration Points

Lowering paths for Fortran `STOP`, `ERROR STOP`, explicit aborts, and compiler-emitted fatal user diagnostics can call these helpers. It integrates front-end/source location information with runtime termination reporting.

## Risks

The message literal must remain null terminated for the runtime ABI. Source-line conversion uses a particular runtime argument type and must track signature changes. Since these calls terminate or report fatal errors, misuse in recoverable code would change program control flow.

## Test and Build Signals

Build signals include runtime symbol lookup for `Exit`, `Abort`, and `ReportFatalUserError`. Test signals include IR checks for emitted calls and execution tests that validate exit status, abort behavior, and fatal error messages containing the expected text and source location.
