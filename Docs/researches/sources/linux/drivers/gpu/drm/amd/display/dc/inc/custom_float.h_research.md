# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/custom_float.h

## Purpose
`custom_float.h` declares a utility for converting fixed-point display color values into hardware-specific custom floating-point register formats.

## Important APIs/data structures
The only API is `convert_to_custom_float_format(struct fixed31_32 value, const struct custom_float_format *format, uint32_t *result)`. It takes a DC fixed31_32 value, a format descriptor, and writes the encoded register value into `result`, returning success as `bool`.

The function depends on `struct fixed31_32` and `struct custom_float_format`, which are pulled through included hardware/color headers.

## Control flow
Callers compute a color-management or OPP-related value in fixed31_32 format, provide a target encoding descriptor, and use the returned `uint32_t` result for register programming. A false return indicates the input cannot be represented or encoded as requested.

## Dependencies
The header includes `bw_fixed.h`, `hw_shared.h`, and `opp.h`. Those provide the numeric and hardware-format definitions needed by the conversion function.

## Integration points
This utility integrates with color pipeline programming, especially OPP/DPP register programming where hardware expects compact custom-float encodings rather than software fixed-point values.

## Risks
The conversion is format-sensitive: exponent/mantissa size, sign handling, and clamping must match the hardware register definition. Any mismatch can lead to visible color or brightness errors. The header only declares the function, so users rely on the out-of-line implementation for range validation.

## Test/build signals
Build signals are successful linkage of the conversion implementation into color/OPP users. Test signals should include known fixed31_32-to-register vectors, boundary values, negative handling if supported by the format, and visual/color-state checks after programming.
