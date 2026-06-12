# Research: sources/linux/drivers/media/tuners/tda18271-common.c

## Purpose
This file provides shared low-level support for the TDA18271 tuner: I2C gate selection, register reading/writing, register initialization, standby mode programming, PLL calculations, frequency-dependent register calculations, and debug printing.

## Important APIs/Data Structures
- `tda18271_i2c_gate_ctrl()` chooses analog or digital demod gate based on configuration and current tuner mode.
- `tda18271_read_regs()` and `tda18271_read_extended()` update the cached register image from hardware.
- `tda18271_write_regs()` writes cached register ranges, chunking according to `small_i2c` and locking the I2C bus for private transfers.
- `tda18271_init_regs()` fills all 39 cached registers with C1/C2 defaults and performs image-rejection calibration sequences.
- `tda18271_calc_*()` helpers update cached bit fields using lookup functions from `tda18271-maps.c`.

## Control Flow
Higher-level tuning code updates cached registers and then calls `tda18271_write_regs()`. The write helper opens the chosen I2C gate, locks the adapter segment when requested, sends chunks beginning with the starting register, then unlocks and closes the gate. Init is more strict: it opens the gate and locks the bus once, writes full defaults, runs AGC setup and low/mid/high image calibration command sequences with sleeps, synchronizes, then releases the bus. PLL and map calculation functions do not write hardware directly; they mutate `priv->tda18271_regs` for later writes.

## Dependencies
The file depends on `tda18271-priv.h`, `tuner-i2c.h` types, Linux I2C transfer/bus locking APIs, delay functions, and lookup functions supplied by the maps file.

## Integration Points
`tda18271-fe.c` calls these functions for init, tune, calibration, and standby. The gate function integrates with either `fe->ops.analog_ops.i2c_gate_ctrl` or `fe->ops.i2c_gate_ctrl`. Debug output is shared through `_tda_printk()` and the debug masks declared in the private header.

## Risks
The register cache includes write-only registers, so extended reads intentionally skip them; incorrect cache handling can write stale or unknown values. `BUG_ON()` guards invalid write ranges but would crash the kernel if callers pass bad parameters. I2C bus locking is essential during init; changing it can interleave transactions with other devices. Hardware timing sleeps are fixed and may be sensitive.

## Test/Build Signals
Build signals include successful linkage with `tda18271-fe.c` and `tda18271-maps.c`. Runtime signals include clean register dumps under debug, successful full-register initialization, no I2C transfer count errors, correct operation with small-I2C chunk settings, and stable standby transitions.
