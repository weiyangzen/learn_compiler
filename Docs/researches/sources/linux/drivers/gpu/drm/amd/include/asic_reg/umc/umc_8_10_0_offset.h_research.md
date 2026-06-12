# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/umc/umc_8_10_0_offset.h

## Purpose

This generated-style AMDGPU register offset header names a small UMC 8.10.0 register subset used for graphics ECC reporting and machine-check-address/status access. It gives driver code symbolic register names instead of embedding raw offsets for GECC counters, MCA UMC status/address records, and GECC fatal-error control.

## Important APIs/Data Structures

The file exposes only preprocessor macros under `_umc_8_10_0_OFFSET_HEADER`.

- `regUMCCH0_0_GeccErrCntSel` at `0x0328` selects and enables GECC/poison error counting.
- `regUMCCH0_0_GeccErrCnt` at `0x0329` holds correctable and uncorrectable GECC counter fields.
- `regMCA_UMC_UMC0_MCUMC_STATUST0` at `0x03c2` exposes MCA UMC status.
- `regMCA_UMC_UMC0_MCUMC_ADDRT0` at `0x03c4` exposes MCA UMC error address.
- `regUMCCH0_0_GeccCtrl` at `0x0053` controls fatal handling for uncorrectable errors.
- Each register has a `_BASE_IDX` macro, and all base indices are `2`.

## Control Flow

There is no executable control flow. The include guard makes the offset macros visible once, and consumers combine the `reg*` constants with AMDGPU register-access helpers. The logical flow is external: error handling code selects GECC counting, reads count/status/address registers, and may configure GECC fatal behavior through the paired mask header.

## Dependencies

This header has no local includes, functions, structs, or enum dependencies. Its practical dependencies are AMDGPU register read/write helpers, ASIC selection logic that chooses UMC 8.10.0 definitions, and `umc_8_10_0_sh_mask.h` for field positions in the same registers.

## Integration Points

The main integration points are UMC ECC telemetry and RAS paths. Driver code can read GECC counters, inspect MCA validity/error-class bits, recover an error address from `MCUMC_ADDRT0`, and control whether uncorrectable GECC events become fatal. The `reg*` naming and base index `2` distinguish this generation from older `mm*` UMC headers and from newer base-index-0 variants.

## Risks

These constants are hardware contracts. A wrong offset or base index could read stale data, write a control bit into the wrong register window, or misreport memory errors. The header supplies offsets only, so users must pair it with the matching 8.10.0 mask header; mixing with 8.7.0 or 8.14.0 field headers can compile while changing behavior.

## Test/Build Signals

Compile coverage should confirm the include guard and macro spellings. Runtime signals are ECC/RAS tests on UMC 8.10.0 hardware: enabling GECC counts, injecting or observing correctable/uncorrectable errors, reading MCA status/address validity bits, and verifying fatal-error control behavior.
