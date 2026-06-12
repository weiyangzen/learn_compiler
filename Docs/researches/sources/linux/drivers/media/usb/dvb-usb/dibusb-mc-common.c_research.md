# Research: sources/linux/drivers/media/usb/dvb-usb/dibusb-mc-common.c

## Purpose
This file provides shared frontend and tuner attach support for DiBUSB devices using DiB3000M-C/P demodulators. It contains demod AGC/config presets, attach logic that handles multiple default I2C addresses, and tuner attach logic with board-specific IF calibration.

## Important APIs/Data Structures
- `dib3000p_mt2060_agc_config` and `stk3000p_dib3000p_config` configure DiB3000P with MT2060 tuner behavior.
- `dib3000p_panasonic_agc_config` and `mod3000p_dib3000p_config` configure fallback Panasonic PLL behavior.
- `dibusb_dib3000mc_frontend_attach` attaches `dib3000mc` and populates `struct dibusb_state.ops.pid_parse` and `.pid_ctrl`.
- `dibusb_dib3000mc_tuner_attach` attaches MT2060 when present, otherwise falls back to `DVB_PLL_ENV57H1XD5`.
- `stk3000p_mt2060_config` defines the MT2060 I2C address.

## Control Flow
Frontend attach optionally delays for Lite-On warm devices, tries the DiB3000P default I2C address first, then tries the DiB3000MC default address. On success it stores PID operation callbacks so common DiBUSB PID filtering can reach the demod. Tuner attach computes an IF1 adjustment from EEPROM on Lite-On and selected MOD3001 devices, requests the demod's tuner I2C master, then attempts MT2060 attach. If MT2060 attach succeeds it marks `mt2060_present` and switches the demod configuration to the MT2060 preset; otherwise it attaches a Panasonic PLL.

## Dependencies
The file includes `dibusb.h` and depends on the DiB3000MC demod module, MT2060 tuner module, DVB PLL helper, DiBUSB EEPROM helper from `dibusb-common.c`, and USB vendor/product constants.

## Integration Points
`dibusb-mc.c` references both exported attach functions from its property block. The common DiBUSB stream/PID helpers rely on the `struct dibusb_state` fields populated here. The tuner attach path integrates with demod-provided I2C gating via `dib3000mc_get_tuner_i2c_master`.

## Risks
The IF calibration reads raw EEPROM bytes and has device-specific sign conventions; incorrect interpretation affects tuner lock. The fallback from MT2060 to Panasonic PLL hides tuner detection failures, so diagnostics may require extra logging. PID callbacks are installed only after frontend attach success; common PID operations must tolerate missing state on attach failure.

## Test/Build Signals
Build should resolve exported symbols for `dibusb-mc.c`. Runtime signals include frontend attach at either default DiB3000 address, EEPROM IF calibration logs or warnings on Lite-On/MOD3001, successful MT2060 or Panasonic tuner attach, PID filtering via DiB3000MC callbacks, and stable lock under DVB-T tuning.
