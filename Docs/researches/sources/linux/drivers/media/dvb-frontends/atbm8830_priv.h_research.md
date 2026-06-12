# Research: sources/linux/drivers/media/dvb-frontends/atbm8830_priv.h

## Purpose
This private header defines ATBM8830 driver state and register addresses used by the C implementation.

## Important APIs/data structures
- `struct atbm_state` stores the I2C adapter, public config pointer, and embedded DVB frontend.
- Register macros cover chip ID, reset controls, I2C gate, TS configuration, lock status, carrier offset, IF/oscillator frequency, analog-detection flags, frame errors, ADC/IQ settings, TPS, AGC, and related demodulator controls.

## Control flow
The header has no executable control flow. `atbm8830.c` uses the register constants to sequence initialization, tune restart, status reads, statistics reads, and I2C gate control.

## Dependencies
It depends on `struct atbm8830_config` and `struct dvb_frontend` being declared before or through the including C file. It is private to the ATBM8830 implementation.

## Integration points
All hardware register access in `atbm8830.c` is named through this header. Adding new demodulator features should add register definitions here and then use them in the C file.

## Risks
Register addresses include multi-byte little-endian fields documented only in comments; incorrect width or byte order in users can silently misprogram the demodulator. The private state stores a config pointer, so lifetime issues in the public config can affect all register programming.

## Test/build signals
Build signal is successful compilation of `atbm8830.c`. Runtime validation comes from correct chip ID readback, successful init sequences, meaningful lock status from `REG_LOCK_STATUS`, and plausible AGC/frame-error statistics.
