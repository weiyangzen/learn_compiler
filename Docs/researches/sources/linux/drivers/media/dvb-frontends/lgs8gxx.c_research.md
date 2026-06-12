# Research: sources/linux/drivers/media/dvb-frontends/lgs8gxx.c

## Purpose
Implements a family driver for Legend Silicon GB20600/DMB-TH demodulators including LGS8913, LGS8GL5, LGS8G42, LGS8G52, LGS8G54, and LGS8G75. It handles IF/ADC setup, DTMB auto-detection, TS output, status, BER, and optional tuner I2C gateway control.

## Important APIs and Data Structures
Uses `struct lgs8gxx_state` from the private header plus `struct lgs8gxx_config` from the public header. Important helpers include register read/write, soft reset, IF frequency programming, auto/manual mode selection, guard-interval auto-lock, MPEG mode setup, firmware load for LGS8G75, and product-specific signal-strength readers. The ops table advertises `SYS_DTMB` and supplies `.write`, `.i2c_gate_ctrl`, tuning, status, BER, SNR, and strength callbacks.

## Control Flow
Attach validates config/I2C, probes register zero, copies ops, and loads LGS8G75 firmware if needed. Init configures ADC voltage, MPEG output, LGS8913 specifics, IF frequency, and AD mode. `lgs8gxx_set_fe()` tunes the RF tuner, launches auto-lock, then fills frontend cache defaults. Auto-lock tries guard intervals and PN combinations, applies detected parameters, enters manual mode, and records current guard interval. Status and metrics branch heavily by product type.

## Dependencies
Depends on DVB frontend core, Linux firmware loading, I2C, delay helpers, 64-bit division, and `lgs8gxx.h`/`lgs8gxx_priv.h`. LGS8G75 requires firmware file `lgs8g75.fw`.

## Integration Points
Board drivers provide product ID, IF/ADC settings, TS wiring, and optional tuner address. DVB core drives the ops, and tuner access can be gated through register `0x01`.

## Risks
Product-specific register maps share code paths, so a bad `prod` value can write wrong registers or alternate addresses. Firmware loading is mandatory for LGS8G75 but attach ignores the return from `lgs8g75_init_data()`. Signal strength may be faked by default for LGS8913. Auto-lock timing and guard-interval probing are hardware-sensitive.

## Test and Build Signals
Build depends on `CONFIG_DVB_LGS8GXX`, `EXPORT_SYMBOL_GPL(lgs8gxx_attach)`, and `MODULE_FIRMWARE(LGS8GXX_FIRMWARE)`. Runtime signals include successful firmware request for LGS8G75, lock after auto-detect, valid I2C gate operation, and nonzero BER/SNR/strength readings.
