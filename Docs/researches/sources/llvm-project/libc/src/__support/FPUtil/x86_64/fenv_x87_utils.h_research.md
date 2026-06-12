# Research: sources/llvm-project/libc/src/__support/FPUtil/x86_64/fenv_x87_utils.h

## Purpose
Provides low-level x87 control/status/environment assembly helpers and exception/rounding utilities.

## Important APIs/Data Structures
The `fputil::x87` namespace exposes control word, status word, full environment descriptor, initialization, exception clear/test/get/set/raise, exception enable/disable, and rounding get/set helpers. It uses `X87StateDescriptor`, `ExceptionFlags`, and `RoundingControl`.

## Control Flow
Getter and setter functions use x87 instructions such as `fnstcw`, `fldcw`, `fnstsw`, `fnclex`, `fnstenv`, `fldenv`, and `fninit`, with MSVC inline assembly alternatives. Higher-level helpers update status or control bits and avoid writes when the requested state is already present.

## Dependencies
It depends on stdint/fenv_t headers, `fenv_x86_common.h`, attributes/config macros, architecture/compiler properties, and sanitizer unpoisoning.

## Integration Points
Both x87-only and combined x86 fenv implementations call this file to manage x87 state and keep it synchronized with MXCSR where needed.

## Risks
Inline assembly constraints and MSVC syntax are architecture-sensitive. `fnstenv` stores a full x87 environment and may have side effects that must match expected fenv semantics. Correct sanitizer unpoisoning is needed because assembly writes memory invisible to MSan.

## Test/Build Signals
Tests should verify control/status word reads, exception flag mutation, mask enable/disable, rounding modes, default initialization, MSVC/GNU assembly builds, and sanitizer builds.
