# Research: sources/gcc/libgm2/libm2pim/target.c

## Purpose
This file supplies compatibility implementations of `exp10`, `exp10f`, and `exp10l` when the target libc does not provide them. It is a narrowly scoped math portability shim used during libm2pim builds.

## Important APIs/Data Structures
The only APIs are the three functions `exp10(double)`, `exp10f(float)`, and `exp10l(long double)`. There are no custom data structures; the implementation simply transforms base-10 exponentiation into the corresponding natural-exponential call using `M_LN10`.

## Control Flow
Each function is conditionally compiled only when the corresponding `HAVE_EXP10*` macro is absent and `M_LN10` is available from `<math.h>`. The body is direct: multiply the input by `M_LN10` and call `exp`, `expf`, or `expl`. If the target already supplies these functions, this file contributes no replacement symbols.

## Dependencies
The file depends on `config.h` and `<math.h>`. It assumes the target libc/toolchain exposes `M_LN10` and the natural exponential functions for the relevant floating-point type.

## Integration Points
`Makefile.in` compiles this source as `libm2pim_la-target.lo` and links it into `libm2pim.la`, so it serves as a low-level compatibility unit for any Modula-2 math wrappers that need base-10 exponentiation on older targets.

## Risks
The shim only exists when `M_LN10` is defined, so platforms lacking both native `exp10*` and `M_LN10` still have a gap. The numerical behavior is delegated entirely to `exp`/`expf`/`expl`, which may not match any target-specific quirks of native `exp10*` implementations. There is also no gm2 module registration here, so integration relies purely on link-time symbol availability.

## Test/Build Signals
The build signal is whether configuration correctly detects missing `exp10*` functions and whether the replacement symbols compile cleanly. Runtime validation would compare `exp10*` results against known powers of ten and edge-case overflow/underflow behavior. This file contains no direct tests or diagnostics.
