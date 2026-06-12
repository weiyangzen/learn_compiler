# Research: sources/linux/drivers/media/dvb-frontends/nxt200x.c

## Purpose
This file implements support for NXT2002 and NXT2004 ATSC 8VSB and Annex-B QAM demodulators. It handles chip detection, firmware upload, microcontroller control, tuner programming, modulation-specific register programming, and DVB frontend status/stat callbacks.

## Important APIs/Data Structures
`struct nxt200x_state` stores the I2C adapter, config callbacks, frontend, detected chip type, and initialization flag. Important helpers include direct and demod-register I2C access, multi-byte register read/write paths that differ between NXT2002 and NXT2004, CCITT CRC generation for firmware chunks, microcontroller stop/start/init helpers, tuner write-through/direct programming, AGC reset, chip-specific firmware loaders, and `nxt200x_ops`.

## Control Flow
`nxt200x_attach()` reads five ID bytes, classifies the chip, validates expected ID/fab/date bytes for NXT2002 or device ID for NXT2004, and returns a frontend. `init` performs chip-specific firmware request and register setup once. `set_frontend` stops the microcontroller, programs transport clock mode through `set_ts_params`, asks tuner ops to calculate/write tuner registers, resets AGC, writes demod/SDM/AGC/FEC settings based on modulation and chip type, restarts the microcontroller, and performs extra NXT2004 initialization. Status reads register `0x31`; SNR/strength/BER/ucblocks read multi-register metrics.

## Dependencies
The file depends on Linux firmware loading, I2C, DVB frontend APIs, and `nxt200x.h`. It requires external firmware files `dvb-fe-nxt2002.fw` or `dvb-fe-nxt2004.fw` and optional tuner operations (`calc_regs`) from the attached tuner.

## Integration Points
Board drivers call `nxt200x_attach()` with `struct nxt200x_config`, including the demod I2C address and optional `set_ts_params` callback. The DVB core drives frontend ops. Tuner integration occurs through `fe->ops.tuner_ops.calc_regs`.

## Risks
Many register values are magic constants with comments indicating uncertainty. Firmware upload has chip-specific chunking and CRC behavior that must match hardware exactly. Error handling is inconsistent: several helper failures are logged but not propagated. NXT2004 multi-register attribute logic is described as probably not right, so refactors should preserve observed behavior.

## Test/Build Signals
Build signals include `CONFIG_DVB_NXT200X` users resolving `nxt200x_attach`. Runtime signals include chip ID logs, successful firmware request/upload, tuner lock for NXT2004 direct tuner writes, lock bit `0x20` in status register `0x31`, nonzero SNR/strength readings, and stable ATSC/QAM tuning.
