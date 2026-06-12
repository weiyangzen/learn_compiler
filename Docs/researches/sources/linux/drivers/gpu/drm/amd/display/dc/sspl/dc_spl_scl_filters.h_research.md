# Research: sources/linux/drivers/gpu/drm/amd/display/dc/sspl/dc_spl_scl_filters.h

## Purpose

This header exposes the legacy DSCL scaler coefficient selection API for 64-phase filters. It is the small public contract for code that needs raw filter coefficient tables based on tap count and scale ratio.

## Important APIs/Data Structures

- `spl_dscl_get_filter_coeffs_64p(int taps, struct spl_fixed31_32 ratio)` returns a `const uint16_t *` pointing to a static coefficient table.
- The `taps` argument selects the number of filter taps, with behavior implemented in `dc_spl_scl_filters.c`.
- The `ratio` argument is a fixed-point scaler ratio used to choose the appropriate coefficient bucket for multi-tap filters.

## Control Flow

- This header has no executable control flow.
- Callers include this header, compute tap counts and ratios through the SPL scaler setup path, and call the declared getter during DSCL programming.
- Runtime dispatch and invalid-tap behavior live in the companion `.c` file.

## Dependencies

- Includes `dc_spl_types.h` for `struct spl_fixed31_32`, fixed-point constants, Linux integer types, and `SPL_NAMESPACE()`.
- The declaration relies on SSPL namespace expansion, so any build configuration that changes `SPL_PFX_` changes the exported symbol name.

## Integration Points

- Used by non-EASF scaler programming and by the EASF filter setup function when EASF is disabled for a direction.
- Returned coefficient pointers are consumed through `struct dscl_prog_data` filter fields.
- Because this is a public header, any changes to the signature propagate to scaler setup and hardware programming code.

## Risks

- The header does not state valid tap counts or the meaning of `NULL`, so callers must know implementation behavior.
- No coefficient length is returned, leaving length calculation to consumers.
- Ratio convention is not documented here; using reciprocal ratios intended for EASF would select incorrect legacy filter buckets.

## Test/Build Signals

- Build signal: include this header from scaler code and verify `struct spl_fixed31_32` and `SPL_NAMESPACE()` are available through `dc_spl_types.h`.
- API signal: compile failures in DSCL or EASF setup code after edits here indicate public contract breakage.
- Behavioral signal: callers should test tap count 1 as a valid `NULL` bypass case and tap counts 2 through 8 as coefficient-producing cases.
