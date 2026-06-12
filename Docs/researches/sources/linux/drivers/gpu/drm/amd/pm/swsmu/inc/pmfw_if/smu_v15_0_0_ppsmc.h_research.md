# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v15_0_0_ppsmc.h

## Purpose
- Defines SMU 15.0.0 PPSMC response codes and mailbox messages.
- Provides the command contract for PMFW/version queries, VCN/JPEG/UMSCH/VPE/LSDMA power, GFX/FCLK/SOC/VCN/VPE clock constraints, table transfers, GFX reset, feature query, GFX IMU, GFXOFF, Z-states, and SmartShift status.

## Important APIs/Data Structures
- `PPS_PMFW_IF_VER` records the interface version string.
- `PPSMC_Result_*` defines OK, failed, unknown, prerequisite, and busy responses.
- `PPSMC_MSG_*` macros define command IDs through `PPSMC_Message_Count`.
- Trailing enums define argument values for power sources or clock selectors.

## Control Flow
- Driver issues one mailbox message at a time with optional arguments, then interprets the result code.
- Table transfer uses `TransferTableSmu2Dram` and `TransferTableDram2Smu`; unlike some older headers, explicit high/low address setup messages are not present in this compact command list.
- Power sequencing uses paired commands for VCN, JPEG, UMSCH, VPE, and LSDMA blocks.
- Policy flow uses GFXOFF allow/disallow, Z-state allow, SmartShift status, and soft clock min/max commands.

## Dependencies
- Depends on SMU 15.0.0 PMFW command numbering.
- Depends on `smu_v15_0_0_pmfw.h` and `smu15_driver_if_v15_0_0.h` for status/table layouts.
- Requires caller code to know how table transfer addresses are established for this generation.

## Integration Points
- Used by AMDGPU SMU 15.0.0 command dispatch.
- Integrates with media/accelerator management through VCN, JPEG, UMSCH, VPE, and LSDMA commands.
- Integrates with platform policy through SmartShift, Z-state, GFXOFF, and clock limit messages.

## Risks
- The command set is compact and differs from SMU 14 variants; shared code must not assume missing address or hard-min commands exist.
- Power-gating commands need sequencing with consumers to avoid powering down active blocks.
- Busy responses are expected during firmware transitions and should not be treated as hard failures without retry policy.

## Test/Build Signals
- Build success validates command definitions.
- Runtime validation should include test/version, feature query, table transfer, GFXOFF, Z-state, SmartShift status, VCN/JPEG/UMSCH/VPE/LSDMA power transitions, and reset/unload paths.
- Media playback and accelerator workloads are useful integration tests for power sequencing.
