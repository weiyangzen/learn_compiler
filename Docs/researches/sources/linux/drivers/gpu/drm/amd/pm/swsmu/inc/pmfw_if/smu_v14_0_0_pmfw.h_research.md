# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v14_0_0_pmfw.h

## Purpose
- Defines SMU 14.0.0/14.0.1 PMFW feature bits, firmware header shape, and packed firmware status structures.
- Extends `smu14_driver_if_v14_0_0.h` with firmware feature-state and boot/header metadata.

## Important APIs/Data Structures
- Includes `smu14_driver_if_v14_0_0.h` and uses one-byte packing.
- `FEATURE_*` macros define 63 feature positions, including VCN/VPE/ISP/IPU, low-power DCN clocks, Z-states, CPPC, DVO, ATHUB PG, P3T, PCC, Smart L3, and variant-specific reserved meanings.
- `SMU_Firmware_Header` records firmware image metadata and references `SMU14_Firmware_Footer`.
- `FwStatus_t` and `FwStatus_t_v14_0_1` provide packed status layouts for related firmware variants.

## Control Flow
- Firmware header data is consumed during firmware loading/validation.
- PMFW writes status tables; driver code reads feature and DPM state snapshots.
- Variant-specific status structs allow code to parse the correct layout for 14.0.0 versus 14.0.1.

## Dependencies
- Depends on exact binary layout agreement with PMFW and on the included SMU 14.0.0 driver interface.
- Feature meanings differ by subversion according to comments, so firmware version detection is a dependency.
- Pairs with `smu_v14_0_0_ppsmc.h` for mailbox commands.

## Integration Points
- Used by AMDGPU SMU 14.0.0/14.0.1 firmware loading, feature reporting, and PM status paths.
- Firmware header integrates with the PSP/firmware loading path that validates or interprets image metadata.
- Feature bits tie display, media, ISP/IPU/VPE, CPPC, and low-power policy to PMFW state.

## Risks
- Comments note subversion-specific meanings for several feature bits; using one static interpretation across 14.0.0 and 14.0.1 can misreport features.
- Packed status layout must remain byte-exact.
- `NUM_FEATURES` is 63, so high-bit masking still requires 64-bit operations.

## Test/Build Signals
- Build success confirms inclusion by SMU 14.0.0 code.
- Runtime validation should check firmware header parsing, feature-status reads, and correct selection of `FwStatus_t` variant.
- Workload, idle, suspend, VCN/VPE, ISP/IPU, and CPPC tests should exercise feature transitions.
