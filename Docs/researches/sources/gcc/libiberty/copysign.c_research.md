# Research: sources/gcc/libiberty/copysign.c

## Purpose
`copysign.c` provides a `double copysign(double x, double y)` implementation for environments that do not supply a suitable libc version. It preserves the magnitude of `x` while copying the sign bit from `y`.

## Important APIs/Data Structures
- Public API: `double copysign (double x, double y)`.
- Internal representation helpers:
  - `__ieee_double_shape_type` unions for big-endian and little-endian layouts.
  - `__ieee_float_shape_type` unions, defined here but not used by `copysign`.
- Configuration macros: `__IEEE_BIG_ENDIAN`, `__IEEE_LITTLE_ENDIAN`, and `__SMALL_BITFIELDS`.

## Control Flow
- If IEEE endianness macros are available, the implementation loads `x` and `y` into `__ieee_double_shape_type` unions, assigns `a.number.sign = b.number.sign`, and returns the modified `a.value`.
- If no IEEE layout macro is defined, it falls back to a sign-flip comparison:
  - negate `x` when `x` and `y` have opposite signs according to relational comparisons,
  - otherwise return `x` unchanged.
- There is no dynamic allocation, no external callback path, and no error return path.

## Dependencies
- Includes only `ansidecl.h`.
- Relies on compile-time platform macros to decide whether direct bitfield-based sign copying is safe.
- The fallback path depends only on standard floating-point comparisons.

## Integration Points
- Intended to be selected into `libiberty` via build-system replacement-object logic when system `copysign` is missing or unsuitable.
- Shares the general `HAVE_CONFIG_H`/replacement-function ecosystem established by `configure.ac`, even though this file itself does not include `config.h`.

## Risks
- The bitfield-based path is tightly coupled to compiler-specific bitfield layout and the correctness of `__IEEE_*_ENDIAN` macros. A wrong configuration will compile but produce incorrect sign handling.
- The non-IEEE fallback uses relational comparisons, so it does not reproduce exact IEEE behavior for edge cases like negative zero and some NaN cases.
- `__ieee_float_shape_type` is dead weight in this file for `copysign`; its presence increases maintenance surface without contributing to the exported function.

## Test/Build Signals
- Successful builds depend on the target defining a compatible integer/bitfield model for the selected union layout, or otherwise taking the portable fallback.
- Useful validation signals are behavior checks for `copysign(1.0, -2.0)`, `copysign(-3.0, 4.0)`, negative zero propagation, and NaN sign preservation.
- Because the implementation is a fallback utility, the primary build signal is whether `configure` selects this object into the library rather than deferring to system libc.
