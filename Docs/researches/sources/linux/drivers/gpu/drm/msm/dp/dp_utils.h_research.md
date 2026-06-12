# Research: sources/linux/drivers/gpu/drm/msm/dp/dp_utils.h

## Purpose

`dp_utils.h` declares SDP header parity helpers and defines the bit positions and masks used to pack four DP SDP header bytes and their parity bytes into two 32-bit hardware words.

## Important APIs/Data Structures

- Header and parity bit-position defines describe the intended byte placement for HB0-HB3 and parity bytes.
- `HEADER_0_MASK` through `HEADER_3_MASK` and `PARITY_0_MASK` through `PARITY_3_MASK` are used with `FIELD_PREP()`.
- Public functions are `msm_dp_utils_get_g0_value()`, `msm_dp_utils_get_g1_value()`, `msm_dp_utils_calculate_parity()`, and `msm_dp_utils_pack_sdp_header()`.
- The API references DRM's `struct dp_sdp_header`.

## Control Flow

The header has no executable control flow. Callers build an SDP header, pass it to `msm_dp_utils_pack_sdp_header()`, and then write the returned two-word buffer to the DP generic SDP header registers.

## Dependencies

It depends on Linux bitfield and bit macros and DRM DP helper definitions for SDP structures. Those dependencies keep packing code symbolic rather than open-coded shifts in users.

## Integration Points

- `dp_utils.c` implements the declarations and mask semantics.
- `dp_panel.c` uses the packing function when enabling VSC SDP for YUV420.
- The masks align with generic SDP register layout definitions in `dp_reg.h`.

## Risks

- The bit-position constants and masks must remain consistent; changing one without the other can silently corrupt packet headers.
- The helper is DP-specific and assumes MSM DP register packing, so it should not be reused for unrelated packet layouts without verification.
- Consumers must provide valid `struct dp_sdp_header` content and a two-word output buffer.

## Test/Build Signals

- Compilation verifies declarations and mask use with `FIELD_PREP()`.
- Unit-style validation can compare parity outputs and packed words for known SDP headers.
- Runtime validation is visible when VSC SDP-dependent modes, especially YUV420-only modes, display correctly.
