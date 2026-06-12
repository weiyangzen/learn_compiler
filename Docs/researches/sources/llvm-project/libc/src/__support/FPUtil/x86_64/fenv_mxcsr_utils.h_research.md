# Research: sources/llvm-project/libc/src/__support/FPUtil/x86_64/fenv_mxcsr_utils.h

## Purpose
Defines low-level SSE MXCSR utilities for x86 fenv operations.

## Important APIs/Data Structures
The `fputil::sse` namespace exposes `get_mxcsr`, `write_mxcsr`, exception clear/test/get/set/raise, exception enable/disable, and rounding get/set helpers. It uses `ExceptionFlags` and `RoundingControl` from `fenv_x86_common.h`.

## Control Flow
Most functions read MXCSR with `_mm_getcsr`, update status, mask, or rounding fields, and write back with `_mm_setcsr`. `raise_except` ORs status bits and, when `LIBC_TRAP_ON_RAISE_FP_EXCEPT` is enabled, performs a representative floating operation to trigger an unmasked trap.

## Dependencies
It depends on stdint/fenv_t headers, bit helpers, x86 common fenv definitions, architecture/compiler/sanitizer macros, and `<immintrin.h>`.

## Integration Points
`x86_64/FEnvImpl.h` uses these helpers as the SSE side of combined x86 fenv state management.

## Risks
Reserved MXCSR bits must remain zero when writing. `get_except` returns enabled exception masks by inverting MXCSR mask bits, not status flags, so callers must use the correct API. Trap-on-raise uses float operations and depends on compiler preserving volatile side effects.

## Test/Build Signals
Tests should cover status flags, masks, rounding bits, trap-on-raise builds, and preservation of unrelated MXCSR fields such as DAZ/FTZ where applicable.
