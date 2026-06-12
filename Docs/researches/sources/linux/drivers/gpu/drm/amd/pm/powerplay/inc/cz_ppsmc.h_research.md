# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/cz_ppsmc.h

## Purpose
This header defines Carrizo-family PowerPlay SMC message IDs, result codes, fan-control constants, DPM array selectors, and feature masks. It is a firmware ABI header: driver code sends these numeric commands to the SMC and interprets the returned result codes.

## Important APIs/Data Structures
- `FDO_MODE_HARDWARE` and `FDO_MODE_PIECE_WISE_LINEAR` name fan-control algorithm modes.
- `enum FAN_CONTROL` selects fuzzy versus table fan control.
- `enum DPM_ARRAY` names hard/soft min/max DPM arrays.
- `PPSMC_Result_*` constants and `PPSMC_isERROR(x)` encode SMC command result handling.
- `PPSMC_MSG_*` defines cover feature enablement, power gating, clock min/max requests, P-state controls, firmware loading, DRAM/log buffer programming, display configuration, NBDPM, FPS/activity modes, power logging, clock table transfers, average activity queries, and watermarks.
- Feature masks include NB, VDDGFX, VCE, ACP, UVD, CU power-gating, and SCLK DPM bits.

## Control Flow
There is no executable control flow in the header. Consumers construct SMC command packets using the constants and pass them to lower-level SMU/SMC messaging routines. Firmware executes the command and returns a `PPSMC_Result_*` value.

## Dependencies
The header depends only on fixed-width integer typedefs and packing pragmas. Its values must match the Carrizo SMC firmware ABI and any microcode-side definitions when included outside `SMC_MICROCODE`.

## Integration Points
It integrates PowerPlay drivers with Carrizo SMC firmware. Although the Vega20 files in this work item use `vega20_ppsmc.h` instead, this header is part of the same PowerPlay SMC-message family and supplies the message namespace used by older ASIC backends.

## Risks
- Numeric command IDs are ABI, so changing them breaks firmware communication.
- Duplicate message names can exist across ASIC headers with different numeric values; including the wrong ASIC header can send invalid commands.
- The `PPSMC_isERROR` macro assumes the high bit marks failure-like responses.
- Packing must remain compatible with firmware-side expectations.

## Test/Build Signals
Build signals include consumers resolving the expected SMC command constants without name conflicts. Runtime signals for Carrizo-family users include successful SMC command responses, correct DPM/fan/power-gating behavior, and meaningful error handling from `PPSMC_Result_*`.
