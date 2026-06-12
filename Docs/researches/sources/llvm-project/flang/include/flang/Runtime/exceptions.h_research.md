# Research: sources/llvm-project/flang/include/flang/Runtime/exceptions.h

## Purpose
Declares runtime support for IEEE floating-point exception mapping, raising/testing/clearing exception flags, halting control, underflow mode control, and opaque IEEE mode/status storage sizes.

## Important APIs/Data Structures
- `MapException` maps Fortran `IEEE_FLAG_TYPE` bits to the target `fenv.h` exception representation.
- Exception wrappers: `feclearexcept`, `feraiseexcept`, `fetestexcept`, `fedisableexcept`, `feenableexcept`, and `fegetexcept`.
- Capability and mode APIs: `SupportHalting`, `GetUnderflowMode`, and `SetUnderflowMode`.
- Size APIs: `GetModesTypeSize` and `GetStatusTypeSize`.

## Control Flow
Lowering or intrinsic module code passes Fortran exception masks to the runtime. The runtime maps them for the executing target, calls the corresponding floating-point environment routines, and returns status/capability information.

## Dependencies
Includes `entry-names.h`, `<cinttypes>`, and `<cstddef>`. It forward-declares `Descriptor` but does not use it in the declared signatures here.

## Integration Points
Integrates with the IEEE intrinsic modules and values defined in `magic-numbers.h`. The runtime mapping exists to support cross-compilation where compile-time host `fenv.h` constants may not match the execution target.

## Risks
Floating-point environment support is platform-dependent. Denormal exception support and halting control may be unavailable or nonstandard. Cross-compilation makes it important that `MapException` uses runtime target behavior rather than host assumptions.

## Test/Build Signals
Tests should exercise invalid/divide-by-zero/overflow/underflow/inexact masks, unsupported halting behavior, underflow mode no-op paths, and mode/status type sizing. Build signals include availability of all fenv wrapper symbols on supported targets.
