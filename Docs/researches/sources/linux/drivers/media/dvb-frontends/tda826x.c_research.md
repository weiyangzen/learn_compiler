# Research: sources/linux/drivers/media/dvb-frontends/tda826x.c

## Purpose
`tda826x.c` implements Philips TDA8262/TDA8263 DVB-S silicon tuners. It attaches tuner ops to a frontend, programs frequency and baseband bandwidth over I2C, supports sleep power-down with optional loop-through behavior, and reports cached LO frequency.

## Important APIs and Data Structures
`struct tda826x_priv` stores tuner I2C address, adapter, loop-through flag, and cached frequency. Public attachment is `tda826x_attach(fe, addr, i2c, has_loopthrough)`. `tda826x_tuner_ops` provides `.set_params`, `.sleep`, `.get_frequency`, and `.release`.

## Control Flow
Attach opens the demodulator I2C gate if present, performs a two-message probe read, validates bit `0x80` in the second byte, allocates private state, copies tuner ops, and stores `fe->tuner_priv`. Tuning computes a 1 MHz divider from requested frequency, derives baseband cutoff from symbol rate and rolloff assumptions, fills an 11-byte register block, writes it with gate open, and caches the rounded frequency. Sleep writes a power-down byte adjusted for loop-through availability.

## Dependencies
The driver depends on DVB frontend types, I2C transfers, slab allocation, module parameters, and `tda826x.h`. It expects a demodulator-provided `.i2c_gate_ctrl` when the tuner sits behind a demodulator gate.

## Integration Points
Satellite demodulator drivers call tuner `.set_params` during frontend tuning. `tda10086.c` can query `.get_frequency()` after tuning to compute demodulator offset. The attach helper is exported for board drivers.

## Risks
The bandwidth formula assumes rolloff 0.35 and clamps to 5 to 36 MHz; unusual signals may need different filtering. Probe only checks a status bit and may not distinguish all tuner variants. I2C gate errors are not always fatal beyond the transfer return value.

## Test and Build Signals
Build signal is `CONFIG_DVB_TDA826X`. Runtime signals include successful probe read, frequency cache rounded to 1 MHz, lock in the paired demodulator over low/high L-band frequencies, and correct sleep behavior with and without RF loop-through.
