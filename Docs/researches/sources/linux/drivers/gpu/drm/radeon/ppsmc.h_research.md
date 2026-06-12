# Research: sources/linux/drivers/gpu/drm/radeon/ppsmc.h

## Purpose

`ppsmc.h` defines shared PowerPlay SMC flags, result codes, fan-control modes, and SMC message IDs used by Radeon DPM implementations across several ASIC families. It is a compact host/firmware command vocabulary rather than an implementation file.

## Important APIs/Data Structures

- Software-state flags include `PPSMC_SWSTATE_FLAG_DC`, `PPSMC_SWSTATE_FLAG_UVD`, `PPSMC_SWSTATE_FLAG_VCE`, and `PPSMC_SWSTATE_FLAG_PCIE_X1`.
- Thermal, system, extra, watermark, and state flags describe firmware policy bits such as internal/external thermal protection, GPIO DC detection, GDDR5, regulator-hot handling, AC-to-DC actions, PowerBoost, and deep-sleep behavior.
- `enum FAN_CONTROL` selects fuzzy or table-based fan control.
- `PPSMC_Result` is an 8-bit firmware response type with `PPSMC_Result_OK` and `PPSMC_Result_Failed`.
- `PPSMC_Msg` is a 16-bit message type, while some message macros are explicitly typed as 8-bit, 16-bit, or 32-bit constants depending on generation.
- Message IDs cover halt/resume, software-state switching, forced levels, thermal interrupts, AC/DC, CAC, fan control, UVD/VCE/ACP/SAM power, ULV, DPM enable/disable, enabled masks, forced levels, PCIe DPM, voltage requests, package power limits, overdrive TDP, deep sleep, and frequency query APIs.

## Control Flow

This header has no executable control flow. Runtime control is performed by callers that write one of the `PPSMC_MSG_*` values into a mailbox register or SMC interface, then poll or read a firmware response. The message selected determines whether firmware changes state, gates a media block, adjusts DPM masks, starts fan control, or returns a frequency.

## Dependencies

- The header depends on fixed-width integer types and packed-structure pragmas.
- It is paired with ASIC-specific SMC layout headers such as `nislands_smc.h`; this file names the common commands and flags, while family headers describe table payloads.
- Consumers need hardware mailbox definitions and helpers from generation-specific register headers and Radeon DPM source files.

## Integration Points

- DPM implementations use `PPSMC_Msg` constants when sending SMC commands during boot, suspend/resume, power-source changes, display changes, UVD/VCE activity changes, thermal events, and overdrive operations.
- SMC state table builders use the flag definitions to populate firmware-visible state metadata.
- Fan-control code uses `FAN_CONTROL` and fan-start/stop messages to coordinate host policy with firmware control.

## Risks

- Message IDs are firmware ABI values; changing or reusing them incorrectly can cause the SMC to execute the wrong command.
- The file contains family-specific blocks with overlapping semantic names and one duplicated `PPSMC_MSG_PCIeDPM_Disable` definition. Consumers must use the message set appropriate for the target ASIC.
- The nominal typedef `PPSMC_Msg` is 16-bit, but some macros are 32-bit for TN-era messages; callers that truncate blindly can lose command bits.
- Flags are terse and firmware-specific, so incorrect combinations can produce subtle power, display, or thermal behavior rather than an immediate compile failure.

## Test/Build Signals

- Build signal: DPM code should compile without enum or macro type conflicts when including this header with family SMC headers.
- Runtime signal: successful SMC command acknowledgements, DPM enable/disable, UVD/VCE power toggles, fan control, and frequency-query responses validate message use.
- Failure signal: timeout waiting for SMC response, `PPSMC_Result_Failed`, unexpected fixed clocks, broken thermal throttling, or media-block power failures point to command or flag misuse.
