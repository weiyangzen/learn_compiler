# Research: sources/linux/drivers/gpu/drm/amd/display/dc/sspl/spl_custom_float.c

## Purpose

This file converts SSPL `fixed31_32` values into a configurable compact floating-point bit layout. It supports caller-specified mantissa width, exponent width, and optional sign bit, then packs the resulting fields into a `uint32_t`.

## Important APIs/Data Structures

- `spl_build_custom_float()` normalizes a `struct spl_fixed31_32` input and computes sign, mantissa, and exponent fields.
- `spl_setup_custom_float()` validates and packs the computed fields into the output integer.
- `spl_convert_to_custom_float_format()` is the public API that combines build and pack stages.
- The implementation consumes `struct spl_custom_float_format` from the header, including `mantissa_bits`, `exponenta_bits`, and `sign`.

## Control Flow

- Zero input returns sign false, mantissa 0, and exponent 0.
- Negative input sets the negative flag only when the format supports a sign bit, then converts the magnitude to positive for normalization.
- Values below 1.0 are left-shifted until they reach the normalized range, decrementing the biased exponent. If the required shift exceeds the exponent bias, the result underflows to zero fields.
- Large values are right-shifted until they fit under the mantissa maximum, incrementing the biased exponent.
- The mantissa is computed as `value - 1.0`, clamped to zero if outside the expected range, shifted by the mantissa bit count, and floored.
- Packing copies mantissa bits first, exponent bits after the mantissa, and the sign bit after both when enabled.

## Dependencies

- Includes `spl_debug.h` for `SPL_BREAK_TO_DEBUGGER()` on field overflow during packing.
- Includes `spl_custom_float.h` for format declarations and the public prototype.
- Uses fixed-point helpers from `spl_fixpt31_32.h`, including comparisons, shifts, subtraction, floor, negation, and `spl_fixpt_from_fraction()`.
- Uses Linux integer and boolean types through SSPL headers.

## Integration Points

- The public converter is intended for scaler or display register programming paths that need non-IEEE custom float fields.
- `dc_spl_types.h` includes `spl_custom_float.h`, making the converter part of the general SSPL type and math toolbox.
- Callers provide the exact target bit layout through `struct spl_custom_float_format`, so this implementation is reusable across multiple register formats.

## Risks

- The code uses `1 << (bits + 1)` style expressions, so excessive mantissa or exponent widths can overflow 32-bit shifts.
- `exponenta_mask` and `mantissa_mask` include `bits + 1`, which is a deliberate local validation choice but may be surprising for strict field-width reasoning.
- Negative values in unsigned formats lose the sign and are encoded as positive magnitudes because `negative` is set to `format->sign`.
- Overflow handling clamps mantissa or exponent after triggering a debug break; it does not return a failure status.
- Rounding is limited to `spl_fixpt_floor()` for mantissa extraction, so callers needing round-to-nearest behavior would not get it here.

## Test/Build Signals

- Build signal: this file must compile with the SSPL fixed-point implementation and resolve `SPL_NAMESPACE(spl_fixpt_from_fraction)`.
- Unit signal: test zero, positive one, values below one, values above the mantissa range, signed negative input, and unsigned negative input.
- Boundary signal: test maximum allowed mantissa and exponent bit widths used by actual hardware formats.
- Error signal: debug builds should exercise field overflow cases and verify they trigger `SPL_BREAK_TO_DEBUGGER()`.
