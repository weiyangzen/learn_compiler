# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v14_0_0_ppsmc.h

## Purpose
- Defines SMU 14.0.0 PPSMC result codes and mailbox messages.
- Covers PMFW/version queries, VCN0/VCN1 and JPEG0/JPEG1 power, GFX clock constraints, VCN clock constraints, table transfers, reset, feature query, SOC/FCLK limits, GFX IMU, GFXOFF, Z-states, ISP, UMSCH, VPE, LSDMA, MALL power control, and related DPM table access.

## Important APIs/Data Structures
- `PPS_PMFW_IF_VER` gives the interface version string.
- `PPSMC_Result_*` defines the response-code ABI.
- `PPSMC_MSG_*` macros define command IDs through `PPSMC_Message_Count`.
- Trailing enums define power source and clock selector arguments.

## Control Flow
- Driver sends mailbox commands with optional arguments and checks the response.
- Table transfer uses driver DRAM address high/low setup followed by transfer commands.
- Media and accelerator power flow uses paired power-up/power-down commands for VCN0/1, JPEG0/1, UMSCH, VPE, and LSDMA.
- MALL commands control memory/cache low-power state transitions.

## Dependencies
- Depends on SMU 14.0.0 firmware command compatibility.
- Depends on `smu_v14_0_0_pmfw.h` and `smu14_driver_if_v14_0_0.h` for status/table layouts.
- Requires callers to use VCN0/VCN1-specific command names correctly.

## Integration Points
- Used by AMDGPU SMU 14.0.0 command maps.
- Integrates with display/media stacks through VCN/JPEG, ISP, VPE, UMSCH, MALL, and clock constraints.
- Integrates with reset and unload paths through `GfxDeviceDriverReset` and `PrepareMp1ForUnload`.

## Risks
- Separate VCN0/VCN1 and JPEG0/JPEG1 commands make single-instance assumptions unsafe.
- Spare IDs retain old semantic comments and should not be treated as active clock queries.
- Power-gating and MALL state commands can affect display/memory behavior if sequenced incorrectly.

## Test/Build Signals
- Build success validates command definitions.
- Runtime validation should cover version query, feature query, table transfer, VCN/JPEG instances, ISP tile power, UMSCH, VPE/LSDMA, MALL state/control, GFXOFF, and reset paths.
- Busy/prerequisite handling should be tested around media block transitions.
