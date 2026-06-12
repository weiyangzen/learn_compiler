# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_7_ppsmc.h

## Purpose
- Defines PPSMC response codes and mailbox message IDs for SMU 13.0.7 firmware.
- Covers classic feature-mask commands, table transfers, BACO/D3, DPM limits, GFXOFF, VCN/JPEG, reset, PPT/ACDC, thermal/D-state masks, MGPU fan boost, STB logging, GPO, GFX DCS, audio stutter workaround, UMSCH, VFFLR, memory page retirement, priority gain, IH host interrupts, and UCLK shadow.

## Important APIs/Data Structures
- `PPSMC_Result_*` defines standard response values.
- `PPSMC_MSG_*` macros provide the command ID ABI.
- `PPSMC_Message_Count` marks the highest command range, while gaps preserve firmware numbering.

## Control Flow
- Driver sends command IDs through the SMU mailbox and handles response codes.
- Table and STB logging flows require DRAM address and size setup before transfer/dump commands.
- Power-management flow combines BACO/D3, GFXOFF, GFX DCS, VCN/JPEG, and UMSCH commands depending on device state.

## Dependencies
- Depends on SMU 13.0.7 firmware decoding these exact IDs.
- Depends on matching driver-interface table headers for payloads and table IDs.
- No direct includes are required.

## Integration Points
- Used by AMDGPU SMU 13.0.7 code for command dispatch and platform policy.
- Integrates with RAS through bad memory page retirement and VFFLR/interrupt commands.
- Integrates with display/audio/media through GFXOFF, audio stutter workaround, VCN/JPEG, and UMSCH commands.

## Risks
- Sparse and high-value IDs such as `EnableUCLKShadow` make dense command assumptions unsafe.
- STB-to-DRAM logging requires correct buffer sequencing.
- Some names differ subtly from related variants, such as running versus enabled feature queries.

## Test/Build Signals
- Build success validates symbol definitions.
- Runtime validation should cover version query, feature query, table transfer, STB dump, GFXOFF/GFX DCS, VCN/JPEG/UMSCH, BACO/D3, interrupt allow, VFFLR trigger, and reset paths.
- Recovery tests should verify busy and prerequisite response handling.
