# Research: sources/llvm-project/flang/include/flang/Optimizer/Support/FatalError.h

## Purpose
`FatalError.h` provides a small FIR helper for reporting an MLIR diagnostic and then terminating compilation.

## Important APIs/data structures
The only API is `fir::emitFatalError(mlir::Location, const llvm::Twine &, bool genCrashDiag = true)`, marked `[[noreturn]]`.

## Control flow
The function emits an MLIR error at the given location, then calls `llvm::report_fatal_error("aborting", genCrashDiag)`. The `genCrashDiag` flag controls whether LLVM aborts with crash diagnostics or exits without a backtrace.

## Dependencies
It depends on MLIR diagnostics and LLVM error handling.

## Integration points
Optimizer utilities call this for unsupported or internally inconsistent type/lowering cases where recovery is not implemented.

## Risks
Because it terminates the process, this helper should not be used for normal user diagnostics that could be recovered from. Overuse can degrade diagnostic quality and test isolation.

## Test/build signals
Build coverage is straightforward. Unit or lit tests that trigger fatal paths should check emitted diagnostics and avoid relying on crash-backtrace details.
