# Research: sources/linux/drivers/gpu/drm/amd/display/dc/basics/conversion.h

## Purpose

`conversion.h` declares numeric conversion utilities for AMD display basics code. It exposes fixed-point-to-register conversion, matrix conversion, fraction reduction, and a small `log_2()` wrapper used by display code that wants a local conversion header rather than directly depending on every implementation detail.

## Important APIs/Data Structures

- `fixed_point_to_int_frac()` packs `struct fixed31_32` values into signed integer/fraction register fields with caller-specified integer and fractional widths.
- `convert_float_matrix()` converts an array of internal `fixed31_32` values into `uint16_t` hardware matrix elements.
- `convert_hw_matrix()` converts `uint16_t` hardware matrix elements back into internal `fixed31_32` values.
- `reduce_fraction()` simplifies a numerator/denominator pair and writes the reduced pair through output pointers.
- `log_2(unsigned int num)` is a static inline wrapper around `ilog2(num)`.
- The only explicitly included data structure is `struct fixed31_32` from `include/fixed31_32.h`.

## Control Flow

This header contains no complex flow. It provides function prototypes and one inline function. `log_2()` directly returns `ilog2(num)`, leaving all input constraints and behavior to the underlying kernel helper.

## Dependencies

- Includes `include/fixed31_32.h` for `struct fixed31_32` and fixed-point constants/types.
- Depends on `uint16_t`, `uint32_t`, and `uint8_t` being available through the included display/kernel headers.
- The inline `log_2()` depends on `ilog2()` being declared in the broader compilation environment.
- Implementations for the declared non-inline functions are in `conversion.c`.

## Integration Points

The header is included by display basics users that need conversion helpers. In this subset, `dc_common.c` includes it to call `fixed_point_to_int_frac()` from `build_prescale_params()`, and `conversion.c` includes it to bind declarations to definitions.

Because the functions deal with hardware-facing packed formats, this header is an API boundary between internal fixed-point calculations and register programming code.

## Risks

- The header does not document valid ranges for `integer_bits`, `fractional_bits`, matrix buffer sizes, or fraction denominators; callers must know the hardware format contract.
- `log_2(0)` inherits any invalid-input behavior from `ilog2()`.
- The functions use raw pointers without length coupling beyond `buffer_size`, so callers are responsible for allocation and non-null guarantees.
- Any signature change affects multiple display paths because this is a shared basics header.

## Test/Build Signals

Build validation comes from compiling both `conversion.c` and all users of this header. Useful tests include compile-time checks that `ilog2()` is visible where this header is included, plus unit-style tests around the declared conversion functions. Header-only changes should also be checked for accidental dependency expansion because this file is part of low-level display utility code.
