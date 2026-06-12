# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v12_0_ppsmc.h

## Purpose
- Defines SMU 12.0 PPSMC response codes, mailbox message IDs, and related argument enums.
- Covers GFX power/GFXOFF, ISP/VCN/SDMA/JPEG/MMHUB/ATHUB power, display and video clock constraints, table transfers, overdrive, ATS, GFX reset, post code, frequency queries, power limits, PME restore, and GPU state changes.

## Important APIs/Data Structures
- `PPSMC_Result_*` defines firmware response values.
- `PPSMC_MSG_*` macros define commands through `PPSMC_Message_Count`.
- The trailing enum defines argument IDs for clock types or related message parameters used by DPM frequency messages.
- Comments mark several commands as moved to VBIOS or unsupported, which is part of the compatibility contract.

## Control Flow
- Driver code issues mailbox commands and branches on the response code.
- Table transfer flow sets driver DRAM address high/low before moving tables between SMU SRAM and DRAM.
- Power-gating flow uses paired power-up/power-down messages for ISP, VCN, SDMA, JPEG, MMHUB, and ATHUB.
- Clock policy flow sends soft/hard min/max messages and frequency-query messages.

## Dependencies
- Depends on SMU 12.0 PMFW decoding the exact message numbers.
- Depends on table layout headers for payloads moved by transfer messages.
- Relies on VBIOS ownership for commands annotated as moved to VBIOS.

## Integration Points
- Used by AMDGPU SMU 12.0 power-management code for graphics, multimedia, display, and platform power state transitions.
- Integrates with display/VBIOS policy through commands that are retained but marked as moved.
- Interacts with reset and suspend paths through `GfxDeviceDriverReset`, `GpuChangeState`, and PME-related messages.

## Risks
- Commands marked unsupported or moved to VBIOS should not be treated as generally available.
- Power-gating message order matters for dependent blocks and clock constraints.
- Argument units for clock frequency and power-limit percentage must match firmware expectations.

## Test/Build Signals
- Compile success confirms command names are available to SMU 12.0 code.
- Runtime checks should cover version query, table transfer, GFXOFF, media block power, frequency query/set, power-limit percentage, and reset flows.
- Firmware unknown-command responses are expected if obsolete VBIOS-owned messages are sent on newer firmware.
