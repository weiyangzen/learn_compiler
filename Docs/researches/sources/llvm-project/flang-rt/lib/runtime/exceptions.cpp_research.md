# Research: sources/llvm-project/flang-rt/lib/runtime/exceptions.cpp

## Purpose
Implements IEEE floating-point exception and underflow-mode runtime services used by Fortran `ieee_arithmetic` support.

## Important APIs/Data Structures
Exports `MapException`, `feclearexcept`, `feraiseexcept`, `fetestexcept`, `fedisableexcept`, `feenableexcept`, `fegetexcept`, `SupportHalting`, `GetUnderflowMode`, `SetUnderflowMode`, `GetModesTypeSize`, and `GetStatusTypeSize`. The exception mapping table converts Fortran bit encodings to platform `fenv.h` masks.

## Control Flow
`MapException` validates a 0..63 Fortran exception set and returns the host mask. Clear/raise/test routines combine standard `fenv` calls with x86 MXCSR denormal handling when available. Halting support probes by toggling enable masks. Underflow mode reads or writes x86 flush-zero or aarch64 FPCR bits.

## Dependencies
Uses `flang/Common/fp-control.h`, `<cfenv>`, GNU fenv extensions when present, x86 `<xmmintrin.h>`, and aarch64 GLIBC `<fpu_control.h>`.

## Integration Points
Called by generated runtime entry points for IEEE modules. The APIs are extern "C" runtime symbols and must match frontend lowering expectations.

## Risks
Behavior varies by libc, architecture, and compiler macros. Denormal handling is nonstandard. Device compilation currently crashes for unimplemented exception raising, so accidental device use is a risk.

## Test/Build Signals
Tests should query exception mapping, clear/raise/test flags, halting support, and gradual underflow on supported targets. Build matrix should include GNU/non-GNU libc, x86, aarch64, Windows, and device-compilation conditionals.
