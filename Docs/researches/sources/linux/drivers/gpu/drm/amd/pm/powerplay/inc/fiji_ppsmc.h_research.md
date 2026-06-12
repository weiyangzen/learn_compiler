# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/fiji_ppsmc.h

## Purpose
This header defines Fiji-family PowerPlay SMC flags, message IDs, event status bits, fan-control constants, and the `PPSMC_Msg` typedef. Like other `*_ppsmc.h` files, it is a numeric ABI contract between host driver code and the SMC firmware.

## Important APIs/Data Structures
- Software state flags describe DC, UVD, and VCE state properties.
- Thermal/system/extra flags describe thermal protection type, DC GPIO, GDDR5, regulator-hot state, AC/DC actions, and DPM2 flags.
- Display watermark constants define low/high watermark levels.
- State flags describe auto pulse skip, power boost, TDP fault behavior, power shift, read-margin, and deep-sleep behavior.
- `PPSMC_Result_*` and `PPSMC_isERROR(x)` define firmware response handling.
- A large `PPSMC_MSG_*` namespace covers halt/resume, DPM state changes, thermal interrupts, AC/DC transitions, CAC, fan control, UVD/VCE/ACP/SAM/SDMA power, PCIe and NBDPM controls, voltage controls, logging, firmware loading, BACO, telemetry, AVFS, I2C control, LEDs, HBM thermal/fan controls, and PSM operations.
- `typedef uint16_t PPSMC_Msg;` names the message ID type.

## Control Flow
There is no runtime flow in this header. Driver code uses these constants as command identifiers and state flags when communicating with Fiji SMC firmware. Firmware command handlers implement the actual behavior.

## Dependencies
The header depends on fixed-width integer types and packed layout pragmas. Its constants must remain synchronized with Fiji SMC firmware and any microcode-side copies.

## Integration Points
This file integrates Fiji PowerPlay backends with firmware. It is not the Vega20 message header used by `vega20_hwmgr.c`, but it sits in the same PowerPlay include area and demonstrates ASIC-specific SMC command separation. Consumers must include the correct ASIC-specific header for the hardware generation they target.

## Risks
- Numeric message IDs are firmware ABI and must not be renumbered casually.
- Many message names overlap with other ASIC headers while carrying different values, so include mixups can be severe.
- The file contains both older and newer command ranges, increasing the chance of using unsupported commands on a given firmware.
- Flags describe packed firmware state; unit and bit interpretation errors can cause bad power or thermal behavior.

## Test/Build Signals
Build signals include no macro collisions in Fiji backend consumers. Runtime signals include accepted SMC commands, correct DPM/fan/thermal/BACO/AVFS behavior, and clear error returns when firmware does not support a command.
