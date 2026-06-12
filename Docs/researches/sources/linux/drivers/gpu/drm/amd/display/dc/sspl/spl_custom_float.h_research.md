# Research: sources/linux/drivers/gpu/drm/amd/display/dc/sspl/spl_custom_float.h

## Purpose

This header declares the SSPL custom floating-point conversion interface. It lets scaler code describe a target bit layout and convert `fixed31_32` values into a packed custom float representation.

## Important APIs/Data Structures

- `struct spl_custom_float_format` specifies `mantissa_bits`, `exponenta_bits`, and whether a sign bit is present.
- `struct spl_custom_float_value` stores unpacked mantissa, exponent, packed value, and negative flag, although the current `.c` implementation uses local variables rather than this struct.
- `spl_convert_to_custom_float_format()` converts a `struct spl_fixed31_32` value into a packed `uint32_t` according to the supplied format.

## Control Flow

- This header has no executable code.
- Callers construct a `struct spl_custom_float_format`, pass a fixed-point value and output pointer to `spl_convert_to_custom_float_format()`, and receive a packed register-ready integer.
- Conversion details and validation are implemented in `spl_custom_float.c`.

## Dependencies

- Includes `spl_os_types.h` for Linux integer and boolean types plus `SPL_NAMESPACE()`.
- Includes `spl_fixpt31_32.h` for `struct spl_fixed31_32` and fixed-point helper declarations.
- The public function returns `bool`, but the current implementation returns true for all normal paths and uses debug breaks for packing overflow.

## Integration Points

- Included by `dc_spl_types.h`, making custom float conversion available to SSPL register programming code.
- The packed result is suitable for hardware-specific register fields that do not use standard IEEE formats.
- Namespace expansion allows the same header to participate in builds that prefix SSPL symbols.

## Risks

- The field name `exponenta_bits` is part of the public API and should not be renamed without updating all users.
- The header does not constrain bit widths, so invalid formats can reach implementation-time shift or mask operations.
- `struct spl_custom_float_value` may imply an unpacked API that is not actually exposed.
- The function does not document rounding, underflow, or overflow semantics; callers must understand the `.c` behavior.

## Test/Build Signals

- Build signal: include-order issues surface as unknown `struct spl_fixed31_32`, `uint32_t`, or `bool`.
- API signal: changes to `struct spl_custom_float_format` affect every caller that describes hardware float fields.
- Behavioral signal: tests should confirm packed bit positions for representative signed and unsigned formats.
