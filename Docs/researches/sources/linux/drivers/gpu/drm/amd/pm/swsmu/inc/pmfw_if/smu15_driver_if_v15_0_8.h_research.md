# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu15_driver_if_v15_0_8.h

## Purpose
- Defines SMU 15.0.8 firmware-facing helper tables and constants for software I2C requests, MCA bank dumping, error-code decoding, AVFS debug tables, interrupt contexts, and thermal/MCA clear masks.
- Focuses on MI300-style service/debug interfaces rather than a full DPM clock and PPTable schema.

## Important APIs/Data Structures
- `SwI2cCmd_t`, `SwI2cRequest_t`, and `SwI2cRequestExternal_t` describe the command buffer used for firmware-mediated I2C transactions.
- `MCA_BANK_OFFSET_e`, `ERR_CODE_e`, and `GC_ERROR_CODE_e` encode register offsets and firmware-reported MCA error origins for AID/XCD/MP blocks.
- `AvfsDebugTableMid_t`, `AvfsDebugTableAid_t`, and `AvfsDebugTableXcd_t` expose AVFS/PSM counters, minimum voltages, average voltages, and maximum temperatures for different die/block types.
- `IH_INTERRUPT_ID_TO_DRIVER`, `IH_INTERRUPT_CONTEXT_ID_THERMAL_THROTTLING`, `IH_INTERRUPT_VFFLR_INT`, `THROTTLER_*`, and `ClearMcaOnRead_*` macros define interrupt and MCA clearing ABI values.

## Control Flow
- Driver code builds an I2C command sequence with per-command stop/restart/read-write bits, transfers the table to PMFW, and reads back any returned data.
- MCA dump messages use encoded offsets and indices to request DWORDs from 64-bit MCA registers.
- Firmware sends host interrupts using the defined IH IDs and context IDs; the driver decodes the context and associated throttler or VFFLR state.

## Dependencies
- Requires fixed-width integer types and PMFW support for matching PPSMC messages referenced in comments, such as MCA bank dump and I2C commands.
- Depends on firmware using the same meaning for AID, XCD, MMHUB, VCN, JPEG, SDMA, SOC, and GC error-code values.
- Does not include other headers, so consumers must provide base type definitions.

## Integration Points
- Integrates with SMU 15.0.8 platform code that performs service I2C, RAS/MCA collection, AVFS debug reads, and interrupt handling.
- The software I2C table is a bridge between kernel policy and board/VR devices reachable through PMFW.
- MCA and clear-on-read masks interact with reliability, availability, serviceability logging and driver error recovery.

## Risks
- I2C command buffers are fixed at `MAX_SW_I2C_COMMANDS`; overruns or wrong `NumCmds` values would corrupt reserved fields or confuse firmware.
- MCA offset encoding requires exact DWORD addressing; mistakes can read the wrong register half.
- Clearing MCA entries on read is destructive for diagnostics if mask bits are set incorrectly.
- Error-code enums overlap across MP1 and MP5 domains, so consumers must know which source produced a code.

## Test/Build Signals
- Build success verifies symbol availability for SMU 15.0.8 consumers.
- Runtime validation includes successful I2C reads/writes, correct MCA register dumps, expected AVFS debug table sizes, and correct host interrupt decoding.
- RAS tests should check both correctable and uncorrectable error logging with clear-on-read flags enabled and disabled.
