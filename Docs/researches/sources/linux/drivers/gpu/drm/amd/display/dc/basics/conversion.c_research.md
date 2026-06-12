# Research: sources/linux/drivers/gpu/drm/amd/display/dc/basics/conversion.c

## Purpose

`conversion.c` implements numeric conversion helpers used by AMD display code. It converts display-core `fixed31_32` values to and from compact hardware register formats, converts color-matrix arrays into the S2D13 register representation, and reduces integer fractions by their greatest common divisor.

## Important APIs/Data Structures

- `fixed_point_to_int_frac(struct fixed31_32 arg, uint8_t integer_bits, uint8_t fractional_bits)` packs a signed fixed-point value into a sign plus integer/fraction bit field.
- `convert_float_matrix(uint16_t *matrix, struct fixed31_32 *flt, uint32_t buffer_size)` clamps each `fixed31_32` element to the S2D13 range and stores the hardware register encoding in a `uint16_t` matrix.
- `convert_hw_matrix(struct fixed31_32 *matrix, uint16_t *reg, uint32_t buffer_size)` decodes S2D13-style hardware register values back into `fixed31_32` elements.
- `reduce_fraction(uint32_t num, uint32_t den, uint32_t *out_num, uint32_t *out_den)` divides numerator and denominator by their GCD.
- Internal helpers include `int_frac_to_fixed_point()` for decoding packed integer/fraction values and `find_gcd()` for Euclidean GCD calculation.
- S2D13 constants use `DIVIDER`, `S2D13_MIN`, and `S2D13_MAX`; despite the comment saying `[-3.00...0.9999]`, the code clamps to `-3.0` through `+3.0`.

## Control Flow

`fixed_point_to_int_frac()` computes the target fractional divisor, floors the absolute input to decide whether the value fits, rounds the scaled fixed-point value when it does, or saturates to the maximum representable value when it does not. Negative values are converted into the two's-complement-like packed range and have the sign bit set.

`convert_float_matrix()` builds fixed-point min/max bounds, loops over `buffer_size`, clamps each source element, calls `fixed_point_to_int_frac()` with `integer_bits = 2` and `fractional_bits = 13`, and writes each result to the destination matrix.

`convert_hw_matrix()` loops over the register array and decodes each element with the same `2.13` layout. `reduce_fraction()` calls `find_gcd()` and divides both outputs by the resulting GCD.

## Dependencies

- Includes `dm_services.h` for kernel/display-manager service definitions.
- Includes `basics/conversion.h` for public declarations.
- Depends on the `fixed31_32` API: `dc_fixpt_floor`, `dc_fixpt_abs`, `dc_fixpt_round`, `dc_fixpt_mul_int`, `dc_fixpt_sub`, `dc_fixpt_from_int`, `dc_fixpt_recip`, `dc_fixpt_lt`, `dc_fixpt_clamp`, `dc_fixpt_from_fraction`, `dc_fixpt_neg`, and `dc_fixpt_zero`.
- Uses `FIXED31_32_BITS_PER_FRACTIONAL_PART` when reconstructing fixed-point values from hardware fields.

## Integration Points

The file backs the public API declared in `conversion.h`. `dc_common.c` uses `fixed_point_to_int_frac()` to generate prescale register values. Color management and matrix programming paths can use `convert_float_matrix()` and `convert_hw_matrix()` to bridge between internal fixed-point math and register payloads.

`reduce_fraction()` is a generic helper for simplifying timing or ratio values before further display calculations or hardware programming.

## Risks

- `reduce_fraction()` does not guard `den == 0` or the `num == 0 && den == 0` case. If GCD becomes zero, division by zero follows.
- `fixed_point_to_int_frac()` uses shifts derived from caller-provided bit counts. Invalid or too-large bit widths can overflow or produce undefined behavior.
- The saturation check is subtle and mixes integer and fixed-point expressions; boundary values around the maximum representable field need regression coverage.
- The S2D13 comment and clamp constants appear inconsistent, which can mislead future maintenance.
- Matrix conversion functions assume non-null input/output pointers and valid `buffer_size`.

## Test/Build Signals

Build coverage requires this file to compile with `conversion.h` and the display fixed-point implementation. Focused tests should cover positive, negative, zero, saturation, and round-trip S2D13 conversions, plus `reduce_fraction()` for normal fractions and zero-edge inputs. Existing users such as `build_prescale_params()` provide integration build signals when display core is compiled.
