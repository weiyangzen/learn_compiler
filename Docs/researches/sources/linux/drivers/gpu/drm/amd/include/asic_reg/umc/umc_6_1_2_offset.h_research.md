# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_1_2_offset.h

## Purpose

`umc_6_1_2_offset.h` defines offsets and base indices for the UMC 6.1.2 ARCT register subset used in ECC error counting and MCA UMC status/address handling.

The header is a generated address map. Field definitions live in `umc_6_1_2_sh_mask.h`, and hardware access policy lives in caller code.

## Important APIs/Data Structures

The public API is guarded by `_umc_6_1_2_OFFSET_HEADER`.

- `mmUMCCH0_0_EccErrCntSel_ARCT` at `0x0360` with base index `1`.
- `mmUMCCH0_0_EccErrCnt_ARCT` at `0x0361` with base index `1`.
- `mmMCA_UMC_UMC0_MCUMC_STATUST0_ARCT` at `0x03c2` with base index `1`.
- `mmMCA_UMC_UMC0_MCUMC_ADDRT0_ARCT` at `0x03c4` with base index `1`.

The numeric offsets match the UMC 6.1.1 header in this group, but the symbols carry the `_ARCT` suffix and the base index changes from `0` to `1`.

## Control Flow

There is no runtime control flow. Consumer flow is:

1. Include UMC 6.1.2 ARCT offset and shift/mask headers.
2. Use `_ARCT` offset names and `_BASE_IDX` values with AMDGPU register access helpers.
3. Read or program ECC counter selection/count registers and read MCA status/address registers.
4. Decode and act on fields in caller-side UMC/RAS code.

## Dependencies

This header has no includes. It depends on AMDGPU's register base-index convention and on the matching `_ARCT` shift/mask names in `umc_6_1_2_sh_mask.h`.

The base index is a significant dependency. Treating this header as a simple rename of UMC 6.1.1 would miss the aperture change.

## Integration Points

ECC counter offsets integrate with UMC error-count collection for ARCT-style register access. MCA offsets integrate with RAS error classification, logging, address reporting, and recovery paths.

The `_ARCT` suffix is the integration cue for code or generated include selection that targets this register-access variant.

## Risks

The identical numeric offsets compared with UMC 6.1.1 can hide the base-index difference during review. A wrong `_BASE_IDX` can access the wrong register aperture even when the offset itself is correct.

Using non-ARCT mask names with ARCT offsets creates name mismatches or incorrect assumptions in consumers. The header also does not specify side effects for counter selection, counter reads, MCA status, or address registers.

## Test/Build Signals

Build signal is successful compilation of ARCT UMC 6.1.2 code with the `_ARCT` register names. Runtime validation should confirm that base index `1` accesses the intended registers by checking ECC counter behavior and MCA status/address reporting on matching hardware.

Regression signs include failures limited to the ARCT UMC path, stale ECC counts, invalid MCA reads, or error addresses that differ from expected injection results.
