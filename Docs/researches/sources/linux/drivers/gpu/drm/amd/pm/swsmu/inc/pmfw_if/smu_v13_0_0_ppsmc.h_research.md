# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_0_ppsmc.h

## Purpose
- Defines PPSMC result and message IDs for SMU 13.0.0 firmware.
- Provides the mailbox contract for feature masks, table transfers, BACO/D3, DPM limits, GFXOFF, VCN/JPEG, reset, PPT, AC/DC, logging, memory configuration, thermal/D-state masks, GPO, STB logging, host interrupts, shadow UCLK, and related platform controls.

## Important APIs/Data Structures
- `PPSMC_Result_*` gives standard firmware response codes.
- `PPSMC_MSG_*` macros define the command namespace and `PPSMC_Message_Count` marks its size.
- The message set includes both classic low/high feature-mask commands and newer operations such as STB-to-DRAM logging and host interrupt allowance.

## Control Flow
- Driver sends a command ID with an optional argument through the SMU mailbox and interprets the response.
- Table operations set high/low DRAM addresses and then transfer selected tables between firmware SRAM and DRAM.
- Power-state operations coordinate BACO, D3, GFXOFF, GFX DCS, and media block power through dedicated command sequences.

## Dependencies
- Depends on SMU 13.0.0 PMFW command numbering.
- Depends on matching driver-interface table headers for table IDs and payload sizes.
- No direct header includes; it is a pure command constant header.

## Integration Points
- Used by AMDGPU SMU 13.0.0 command maps and platform-specific power-management flows.
- Integrates with RAS/logging through STB dump messages and retired memory page messages.
- Integrates with interrupt handling through `AllowIHHostInterrupt` and VFFLR trigger messages.

## Risks
- This command namespace is sparse and evolved; code must not assume contiguous IDs beyond `PPSMC_Message_Count`.
- Feature mask high/low commands coexist with newer all-feature or policy controls on related ASICs, so copying logic between versions is risky.
- Logging buffer address and size setup must be correct before dump commands.

## Test/Build Signals
- Compile success validates command availability.
- Runtime validation should include version query, feature query, table transfer, GFXOFF/GFX DCS, VCN/JPEG, STB dump, host interrupt allow, and reset messages.
- Busy/prerequisite response paths should be exercised during suspend/resume and reset races.
