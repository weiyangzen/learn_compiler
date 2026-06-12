# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_4_ppsmc.h

## Purpose
- Defines SMU 13.0.4 PPSMC response codes and mailbox command IDs.
- Covers GFXOFF, VCN/JPEG/ISP/UMSCH power, clock min/max messages, table transfers, GFX reset, enabled-feature query, power limit, Z-states, GFX IMU, ISP hard-min clocks, and ISP stutter/MMHUB power-gating coordination.

## Important APIs/Data Structures
- `PPS_PMFW_IF_VER` and `PPSMC_Result_*` define interface and response metadata.
- `PPSMC_MSG_*` macros define the command ID namespace through `PPSMC_Message_Count`.
- Trailing enums define message arguments for power sources or clock indexes.
- Reserved messages preserve compatibility for removed active-WGP commands.

## Control Flow
- Driver sends mailbox commands with optional frequency, tile, or policy arguments.
- Table transfers use driver DRAM address high/low followed by transfer commands.
- ISP power flow uses tile-specific power up/down and hard-min clock messages, with stutter/MMHUB coordination commands as needed.

## Dependencies
- Depends on SMU 13.0.4 PMFW command numbering.
- Depends on `smu_v13_0_4_pmfw.h` and `smu13_driver_if_v13_0_4.h` for status and table payloads.
- Requires callers to respect reserved IDs and comments about removed commands.

## Integration Points
- Used by AMDGPU SMU 13.0.4 command mapping.
- Integrates with multimedia and imaging blocks through VCN, JPEG, ISP, and UMSCH commands.
- Integrates with display/low-power policy through GFXOFF and Z-state commands.

## Risks
- ISP tile and clock arguments must match the driver-interface header; wrong values can power or clock the wrong imaging block.
- Reserved IDs should not be interpreted as active commands.
- PMFW busy handling is important around power-gating transitions.

## Test/Build Signals
- Compile success validates command names.
- Runtime validation should include table transfer, GFXOFF, VCN/JPEG, ISP tile power, UMSCH power, GFX IMU enable, and Z-state policy commands.
- Error-path testing should verify unknown/reserved command responses are handled cleanly.
