# Research: sources/linux/drivers/gpu/drm/amd/display/dc/basics/custom_float.c

## Purpose

`custom_float.c` converts internal `fixed31_32` values into a caller-defined packed floating-point format. The target format is described by mantissa width, exponent width, and whether a sign bit is present, allowing display code to program hardware fields that do not use standard IEEE layouts.

## Important APIs/Data Structures

- `convert_to_custom_float_format(struct fixed31_32 value, const struct custom_float_format *format, uint32_t *result)` is the public entry point. It computes sign, mantissa, and exponent fields and packs them into a `uint32_t`.
- `struct custom_float_format` comes from `custom_float.h` and supplies `mantissa_bits`, `exponenta_bits`, and `sign`.
- `build_custom_float()` normalizes the fixed-point input, determines whether it is negative, computes the biased exponent, and derives the mantissa.
- `setup_custom_float()` validates and packs mantissa bits first, exponent bits after the mantissa, and an optional sign bit after the exponent.
- The code uses the spelling `exponenta` consistently for the exponent field.

## Control Flow

`convert_to_custom_float_format()` delegates in two phases. `build_custom_float()` handles numeric interpretation: zero maps to all-zero fields; negative values set the sign only if the format supports a sign bit and are converted to absolute magnitude; values below one are left-shifted until normalized and may underflow to zero if the biased exponent cannot represent them; large values are right-shifted until they fit the mantissa range; otherwise the exponent uses the bias directly.

After normalization, `build_custom_float()` subtracts one to isolate the fractional mantissa, bounds unexpected mantissa values to zero, shifts by the mantissa bit count, and floors to an integer mantissa. `setup_custom_float()` then copies mantissa and exponent bits into the result with simple loops and appends the sign bit when requested.

## Dependencies

- Includes `dm_services.h` for display-manager support and `BREAK_TO_DEBUGGER()`.
- Includes `custom_float.h` for the format structure and public declaration.
- Uses fixed-point helpers such as `dc_fixpt_eq`, `dc_fixpt_lt`, `dc_fixpt_le`, `dc_fixpt_neg`, `dc_fixpt_shl`, `dc_fixpt_shr`, `dc_fixpt_sub`, `dc_fixpt_floor`, `dc_fixpt_from_fraction`, `dc_fixpt_zero`, and `dc_fixpt_one`.
- Depends on standard integer and boolean types from the display/kernel environment.

## Integration Points

This file is the implementation for custom hardware floating-point packing. Register programming paths can define a `custom_float_format` matching a hardware field and pass internal fixed-point values to receive a packed `uint32_t` payload.

It integrates with display fixed-point math rather than native floating point, which is important for kernel code and deterministic display calculations.

## Risks

- Bit masks in `setup_custom_float()` use `(1 << (bits + 1)) - 1`, which accepts one more bit than the later packing loops copy. That may be intentional for hidden-bit style validation, but it is easy to misread and can hide truncation.
- Shifts derived from `mantissa_bits` and `exponenta_bits` can overflow if a caller supplies an invalid format width.
- Negative inputs for unsigned formats are converted to positive magnitude while the sign remains false, so callers must choose formats deliberately.
- Overflow behavior for very large values keeps increasing the exponent without an explicit max-exponent clamp before validation; invalid packed fields trigger `BREAK_TO_DEBUGGER()` and are then masked.
- There are no null-pointer checks for `format` or `result`.

## Test/Build Signals

Build coverage requires `custom_float.h`, the fixed-point implementation, and `dm_services.h`. High-value tests should cover zero, positive normalized values, sub-one values, underflow to zero, negative signed and unsigned formats, large values, and maximum mantissa/exponent boundaries. Hardware-facing integration tests should compare packed register values against known-good encodings for each supported `custom_float_format`.
