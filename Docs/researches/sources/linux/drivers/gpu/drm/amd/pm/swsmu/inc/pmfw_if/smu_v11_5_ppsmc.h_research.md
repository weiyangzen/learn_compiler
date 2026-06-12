# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v11_5_ppsmc.h

## Purpose
- Defines SMU 11.5 PPSMC message IDs and response codes for VanGogh-era firmware.
- Covers GFXOFF, ISP/VCN/JPEG/CVIP power, clock min/max constraints, table transfers, telemetry queries, power/thermal/current readings, DRAM logging, CCLK/DF pstate policy, active WGP control, PPT limits, and GFXOFF residency logging.

## Important APIs/Data Structures
- `PPSMC_Result_*` gives the standard mailbox response code contract.
- `PPSMC_MSG_*` macros define command IDs from `TestMessage` through GFXOFF status and residency messages.
- The trailing `enum` defines power source or related argument values used by some messages.
- `PPSMC_Message_Count` marks the command namespace size.

## Control Flow
- Driver mailbox flow sends a message ID with an argument and checks the returned result code.
- Table flow uses `SetDriverDramAddrHigh/Low` followed by `TransferTableSmu2Dram` or `TransferTableDram2Smu`.
- Telemetry flow uses point queries such as `GetCurrentTemperature`, `GetAveragePower`, and time-constant setters when table reads are not sufficient.

## Dependencies
- Depends on matching SMU 11.5 firmware command decoding.
- Depends on PMFW/driver table headers for transferred payloads.
- Has no direct include statements and relies on the including environment for any base types needed by related code.

## Integration Points
- Used by AMDGPU SMU 11.5 code for clock policy, media/IP block power management, logging, and firmware telemetry.
- Integrates with display and multimedia through VCN/JPEG/ISP/CVIP power and video-related hard-min messages.
- Provides diagnostic hooks for GFXOFF entry count, status, and residency.

## Risks
- Some commands are power or thermal policy setters that can materially change platform behavior if arguments are scaled incorrectly.
- The namespace includes sparse late IDs around GFXOFF logging, so array-based dispatch must use symbolic message count carefully.
- DRAM logging commands require correct buffer address and size sequencing.

## Test/Build Signals
- Build signal is inclusion by SMU 11.5 code.
- Runtime validation should check version query, table transfer, GFXOFF allow/status/residency, VCN/JPEG/ISP power, telemetry reads, and PPT limit commands.
- Busy or prerequisite response handling should be tested for commands sent during firmware transitions.
