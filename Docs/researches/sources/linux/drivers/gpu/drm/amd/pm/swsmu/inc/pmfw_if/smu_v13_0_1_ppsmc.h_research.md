# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_1_ppsmc.h

## Purpose
- Defines SMU 13.0.1 PPSMC response codes and mailbox messages.
- Covers PMFW liveness/versioning, GFXOFF, VCN/JPEG power, soft/hard clock limits, table transfers, GFX reset, enabled-feature query, power-limit percentage, Z-states, and active WGP request/query.

## Important APIs/Data Structures
- `PPS_PMFW_IF_VER` records the interface string.
- `PPSMC_Result_*` macros define response codes.
- `PPSMC_MSG_*` macros define command IDs and comments document expected arguments and deprecated/spare commands.
- A trailing enum defines argument values for power or clock-source commands.

## Control Flow
- Driver sends commands through the SMU mailbox, optionally with frequency or policy arguments in MHz or percentages.
- Table transfers set driver DRAM address high/low, then transfer tables in either direction.
- GFXOFF and Z-state control uses allow/disallow or force messages to inform PMFW about policy constraints.

## Dependencies
- Depends on SMU 13.0.1 firmware using this command numbering.
- Depends on `smu_v13_0_1_pmfw.h` and the Yellow Carp driver interface for table/status layouts.
- Requires callers to honor deprecated and spare command comments.

## Integration Points
- Used by AMDGPU SMU 13.0.1 command maps for clock, media, reset, and low-power control.
- Integrates with display/media through VCN/JPEG and wireless-display clock constraints.
- Integrates with GFX scheduling or harvest policy through active WGP request/query messages.

## Risks
- Deprecated/spare IDs must not be reused by driver-only assumptions.
- Argument units are command-specific; MHz, percentages, and boolean policy values must not be mixed.
- PMFW busy responses require retry logic around table transfer and power-state transitions.

## Test/Build Signals
- Compile success validates command availability.
- Runtime checks should cover `TestMessage`, version query, feature query, table transfer, GFXOFF allow/disallow, Z-state allow/disallow, VCN/JPEG power, and active WGP commands.
- Reset/TDR tests should cover `GfxDeviceDriverReset` and `PrepareMp1ForUnload`.
