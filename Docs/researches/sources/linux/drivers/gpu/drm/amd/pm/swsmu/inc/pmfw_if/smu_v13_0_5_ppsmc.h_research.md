# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_5_ppsmc.h

## Purpose
- Defines SMU 13.0.5 PPSMC response codes and mailbox command IDs.
- Provides a compact command set for GFXOFF, VCN/JPEG, clock limits, GFX reset, driver table addressing/transfers, GFX clock query, enabled-feature query, and MP1 unload preparation.

## Important APIs/Data Structures
- `PPSMC_Result_*` defines response codes.
- `PPSMC_MSG_*` macros define numeric command IDs from `TestMessage` through `PrepareMp1ForUnload`.
- `PPSMC_Message_Count` sets the command namespace size.
- A trailing enum defines arguments for clock or power-source selectors.

## Control Flow
- Driver issues commands through the SMU mailbox and handles OK, failed, unknown, prerequisite, and busy responses.
- Table transfers use high/low DRAM address messages followed by transfer commands.
- Low-power flow uses enable/disable or allow/disallow GFXOFF messages and media power up/down messages.

## Dependencies
- Depends on SMU 13.0.5 PMFW using this exact command numbering.
- Depends on `smu_v13_0_5_pmfw.h` and its driver-interface include for status and table payloads.
- Has no direct include dependencies itself.

## Integration Points
- Used by AMDGPU SMU 13.0.5 command dispatch.
- Integrates with graphics reset/TDR handling through `GfxDeviceDriverReset` and `PrepareMp1ForUnload`.
- Media integration is through VCN/JPEG power and soft-min/soft-max VCN commands.

## Risks
- The command set is much smaller than adjacent SMU 13 variants; copied command maps can send unsupported IDs.
- `GetDriverIfVersion` is late in the namespace rather than near version query, so dense assumptions are unsafe.
- Table address setup must precede transfers and must use the correct address halves.

## Test/Build Signals
- Build success confirms the command constants compile.
- Runtime validation should cover version query, table transfer, GFX clock query, enabled-feature query, GFXOFF, VCN/JPEG power, and reset/unload paths.
- Unknown-command handling should be tested if common code probes optional SMU 13 features.
