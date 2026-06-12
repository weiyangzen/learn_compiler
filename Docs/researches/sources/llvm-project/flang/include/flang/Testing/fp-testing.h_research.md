# Research: sources/llvm-project/flang/include/flang/Testing/fp-testing.h

## Purpose
Provides a scoped test helper for manipulating and restoring the host floating-point environment.

## Important APIs/Data Structures
`ScopedHostFloatingPointEnvironment` saves the original `fenv_t` and, on x86_64, MXCSR state. It supports constructor options for treating subnormal operands as zero and flushing subnormal results, destructor restoration, `ClearFlags`, `CurrentFlags`, and `SetRounding`.

## Control Flow
Construction captures and configures host FP environment; destruction restores it. Static and member functions read/clear exception flags and set rounding mode.

## Dependencies
Depends on `flang/Common/target-rounding.h` and C `<fenv.h>`. Re-exports `RealFlags`, `Rounding`, and `RoundingMode` into the including scope with `using`.

## Integration Points
Used by Flang unit tests for folding, decimal conversion, runtime math, and IEEE behavior that need deterministic host rounding and exception flags.

## Risks
Host and architecture differences matter, especially MXCSR-only x86_64 handling and subnormal behavior. Tests using it must avoid leaking FP state across cases.

## Test/Build Signals
Unit tests should verify flags, rounding, subnormal modes, and restoration. Build signals can vary by platform FP environment support.
