# Research: sources/linux/drivers/media/usb/dvb-usb-v2/mxl111sf-tuner.c

## Purpose
This file implements the MxL111SF CMOS tuner frontend operations and RF tuning logic used by the MXL USB driver across DVB-T, ATSC, ATSC-MH, and Annex B cable modes.

## Important APIs/Data Structures
`struct mxl111sf_tuner_state` stores shared MXL state, config callbacks, IF frequency, current frequency, and bandwidth. Public attachment is `mxl111sf_tuner_attach()`. Important operations include `mxl111sf_tuner_set_params()`, `mxl1x1sf_tune_rf()`, `mxl111sf_calc_phy_tune_regs()`, `mxl1x1sf_tuner_set_if_output_freq()`, tuner lock/status, RF strength, and frequency/bandwidth/IF getters. `mxl111sf_tuner_tuner_ops` exposes these to DVB frontend code.

## Control Flow
Attach allocates tuner state, copies tuner ops into the frontend, and stores `tuner_priv`. `set_params` maps delivery system and bandwidth to an MXL bandwidth code, tunes RF by programming frequency/bandwidth registers, optionally toggles top-master control and IF output in tuner mode, starts tuning, then invokes optional antenna hunting. Status reads synth lock bits; RF strength temporarily switches page, reads RF power registers, and restores page 0.

## Dependencies
The file depends on `mxl111sf-tuner.h`, `mxl111sf-phy.h`, `mxl111sf-reg.h`, DVB frontend properties, and parent callbacks for register I/O and top-master control.

## Integration Points
`mxl111sf.c` attaches this tuner to all detected MXL frontends and supplies the antenna hunt callback. The demod `set_frontend` path calls tuner `set_params` before demod patches.

## Risks
`mxl_phy_tune_rf` is a static mutable register array, so concurrent tuning across multiple frontends would share state; parent frontend locking is important. Invalid or unset DVB-T bandwidth returns `-EINVAL`. RF strength page switching must restore page 0 even on errors.

## Test/Build Signals
Build requires exported attachment and MXL core callbacks. Runtime signals include successful tuning for 6/7/8 MHz DVB-T, ATSC, ATSC-MH, and Annex B, correct cached frequency/bandwidth getters, tuner lock reports, and RF-strength based antenna selection.
