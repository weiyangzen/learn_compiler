# Research: sources/linux/drivers/gpu/drm/amd/display/dc/sspl/dc_spl_scl_easf_filters.h

## Purpose

This header declares the public EASF scaler filter and tuning APIs used by the SPL scaler code. It also defines the small threshold lookup structure used by the EASF implementation to map scale ratios to hardware register values.

## Important APIs/Data Structures

- `struct scale_ratio_to_reg_value_lookup` contains `numer`, `denom`, and `reg_value` fields for ratio-threshold-to-register-value tables.
- `spl_set_filters_data()` fills filter pointers in `struct dscl_prog_data` from `struct spl_scaler_data`, with independent EASF enable flags for vertical and horizontal directions.
- `spl_get_v_bf3_mode()` and `spl_get_h_bf3_mode()` expose BF3 mode lookup results.
- `spl_get_reducer_gain6()`, `spl_get_reducer_gain4()`, `spl_get_gainRing6()`, and `spl_get_gainRing4()` expose event-tap gain/reduction register values.
- `spl_get_3tap_*()` functions expose EASF 3-tap tilt and slope register values.
- `spl_dscl_get_easf_filter_coeffs_64p()` and `spl_dscl_get_easf_filter_coeffs_64p_s1_10()` return raw coefficient table pointers.

## Control Flow

- This file contains declarations only. Runtime control flow is implemented in `dc_spl_scl_easf_filters.c`.
- Callers are expected to compute `struct spl_scaler_data` first, then call `spl_set_filters_data()` or individual coefficient/tuning getters during DSCL programming.
- The getter signatures encode the inputs used by the implementation: tap count and `struct spl_fixed31_32` ratio for tap-sensitive tuning, or ratio alone for BF3 mode selection.

## Dependencies

- Includes `dc_spl_types.h`, which supplies `struct dscl_prog_data`, `struct spl_scaler_data`, and `struct spl_fixed31_32` through the SSPL type stack.
- Depends on the `SPL_NAMESPACE()` macro made available through the SSPL OS/type headers included by `dc_spl_types.h`.
- The declared coefficient APIs depend on `uint16_t`, `uint32_t`, and `bool` from the Linux types included by the SSPL type headers.

## Integration Points

- This header is the contract between the EASF coefficient implementation and the broader SPL scaler programming path.
- `struct scale_ratio_to_reg_value_lookup` is shared with the `.c` implementation but remains visible here, making it available to any future table-driven EASF helpers.
- Consumers use the returned `const uint16_t *` coefficient pointers directly when programming scaler filter memory or related DSCL structures.
- The register getter APIs integrate with EASF fields in `struct dscl_prog_data`.

## Risks

- The header does not document valid tap counts. The implementation supports only 3, 4, and 6 taps for EASF coefficients, while some register getters return 0 for unsupported tap counts.
- The coefficient pointer APIs do not return table size, coefficient format, or error detail beyond possible `NULL`.
- Because `scale_ratio_to_reg_value_lookup` is exposed, external code could construct tables that do not follow the sentinel and ordering assumptions used by the implementation.
- The misspelled `exponenta` style is not present here, but consumers should note that nearby SSPL math APIs have legacy naming conventions that should not be casually renamed.

## Test/Build Signals

- Build signal: any source including this header must already have access to the SSPL fixed-point and type definitions through `dc_spl_types.h`.
- API compatibility signal: changes to function signatures here affect all SPL scaler users that program EASF coefficients or registers.
- Static validation signal: compile warnings around `SPL_NAMESPACE()` expansion or unknown `bool`/integer types indicate include-order breakage.
- Behavioral signal: callers should be tested with EASF enabled independently for horizontal and vertical paths because `spl_set_filters_data()` exposes separate enable flags.
