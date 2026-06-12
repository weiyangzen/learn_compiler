# Research: sources/linux/drivers/media/dvb-frontends/tda826x.h

## Purpose
`tda826x.h` declares the attach API for Philips TDA8262/TDA8263 DVB-S tuners.

## Important APIs and Data Structures
The public API is `tda826x_attach(struct dvb_frontend *fe, int addr, struct i2c_adapter *i2c, int has_loopthrough)`. Parameters identify the existing frontend, tuner I2C address, adapter, and RF loop-through wiring.

## Control Flow
The header conditionally declares the attach function when `CONFIG_DVB_TDA826X` is reachable. Otherwise it provides a warning stub returning `NULL`.

## Dependencies
It includes Linux I2C and media DVB frontend headers. The implementation expects optional `fe->ops.i2c_gate_ctrl` for access through demodulator gates.

## Integration Points
Board drivers use this header to attach tuner ops after creating a satellite demodulator frontend. The loop-through parameter is passed to sleep and power-control behavior.

## Risks
The attach interface has no richer config structure, so future board-specific options would require a signature change or another API. Disabled Kconfig support returns `NULL`.

## Test and Build Signals
Compile both Kconfig paths. Runtime validation includes attach success, loop-through-specific sleep byte behavior, and successful tune through the paired demodulator.
