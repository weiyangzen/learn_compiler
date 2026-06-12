# Research: sources/gcc/libquadmath/sfp-machine.h

## Purpose
Configures the soft-fp machinery used by libquadmath’s software fallback paths, notably `sqrtq`, to match `__float128` layout and host rounding/exception behavior.

## Important APIs/data structures
- Defines `_FP_W_TYPE_SIZE`, `_FP_I_TYPE`, `_FP_W_TYPE`, `_FP_WS_TYPE`.
- Declares NaN/tininess policy macros such as `_FP_NANFRAC_Q`, `_FP_TININESS_AFTER_ROUNDING`, `_FP_KEEPNANFRACP`.
- Rounding/exception hooks:
  - `_FP_DECL_EX`
  - `FP_ROUNDMODE`
  - `FP_INIT_ROUNDMODE`
  - `FP_HANDLE_EXCEPTIONS`

## Control flow
- `FP_INIT_ROUNDMODE` maps `fegetround()` results onto soft-fp’s internal rounding enumerators.
- `FP_HANDLE_EXCEPTIONS` raises inexact indirectly by forcing a floating operation on `double` when the soft-fp exception mask indicates inexact.

## Dependencies
- Host compiler builtins/macros for byte order and type sizes.
- `fegetround()` and `DBL_EPSILON` from the floating environment / `<float.h>` in surrounding users.

## Integration points
- Included by soft-fp sources rather than called directly by the printf/strtod code.
- Must agree with `quadmath-imp.h` and the runtime environment on rounding/tininess policy.

## Risks
- This file explicitly encodes only the subset of IEEE behavior libquadmath cares about; extending soft-fp usage beyond `sqrtq` would likely require more machine definitions.
- Exception raising through a dummy `double` operation is subtle and platform-sensitive.

## Test/build signals
- Correct behavior shows up in software `sqrtq` rounding and inexact exception tests.
- Target word-size and endianness configuration are essential build-time signals.
