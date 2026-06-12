# Research: sources/linux/drivers/media/dvb-frontends/drxd_firm.h

## Purpose
Internal firmware interface for the DRXD hard driver. It centralizes firmware version constants, tuning/calibration constants, and extern declarations for all static register tables defined in `drxd_firm.c`.

## Important APIs/Data Structures
- Version macros `VERSION_MAJOR`, `VERSION_MINOR`, and `VERSION_PATCH` are packed by `DRXD_init()` and written into `SC_RA_RAM_DRIVER_VERSION__AX`.
- Timing and retry constants include `DRXD_MAX_RETRIES`, `HI_I2C_DELAY`, and `HI_I2C_BRIDGE_DELAY`.
- DVB-T calibration constants include TPS power offsets, AGC defaults, oscillator deviation scan parameters, bandwidth constants, impulse response lengths, and difference thresholds.
- Extern arrays expose the table families for HI patches, SC init, A2/B1 FE/CP/CE/EQ/EC init, reset, diversity, delay, and microcode data.
- `DRXD_A2_microcode_length` and `DRXD_B1_microcode_length` declare built-in microcode lengths, although this hard driver path loads firmware files into `state->microcode`.

## Control Flow
This header does not execute code. It shapes control flow indirectly by defining constants used in polling loops, clock correction, bandwidth calculation, and table selection. The implementation chooses the appropriate extern table pointers during `SetDeviceTypeId()` and then calls `WriteTable()` or `DownloadMicrocode()` as needed.

## Dependencies
- Includes `<linux/types.h>` for `u8` and `u32`.
- Includes `drxd_map_firm.h` for register addresses used by firmware table definitions and by hard-driver logic.
- Requires `drxd_firm.c` or another object to provide every declared table and length symbol.

## Integration Points
- `drxd_hard.c` includes this header for both data declarations and hardware constants.
- The version constants integrate with the demodulator SC RAM version register during initialization.
- Bandwidth, oscillator, and gain constants feed `DRX_Start()`, `CorrectSysClockDeviation()`, `SetCfgIfAgc()`, `SetCfgRfAgc()`, and `CDRXD()`.
- The table externs are assigned into `struct drxd_state` members so common init routines can be revision-neutral.

## Risks
- Constants encode hardware-specific units; changing them without matching the firmware and register map can silently degrade lock acquisition or clock correction.
- Extern declarations can drift from table definitions and cause link failures or, worse, wrong table use if names are reused incorrectly.
- Some values are shared across A2 and B1 paths while others are revision-specific, making broad edits risky.
- Retry and delay constants affect I2C command timing; too-small values may create intermittent hardware failures.

## Test/Build Signals
- Build signal: missing extern definitions or register macros fail at compile/link time.
- Runtime signal: `DRXD_init()` writes the packed version and consumes many constants; failures appear as initialization errors, timeout loops, or tuning failures.
- Hardware signal: stable lock across 6/7/8 MHz bandwidths and after oscillator correction exercises the constants in this header.
