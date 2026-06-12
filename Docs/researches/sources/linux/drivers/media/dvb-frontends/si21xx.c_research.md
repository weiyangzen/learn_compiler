# Research: sources/linux/drivers/media/dvb-frontends/si21xx.c

## Purpose
`si21xx.c` implements the Linux DVB frontend driver for Silicon Laboratories SI2109/SI2110 DVB-S demodulators. It exposes a `dvb_frontend_ops` instance for QPSK DVB-S reception, low-level register access over I2C, satellite acquisition setup, status/statistics reads, DiSEqC signalling, LNB tone/voltage control, suspend, and attach/probe-time chip detection.

## Important APIs and Data Structures
- `struct si21xx_state` is the private frontend state. It stores the I2C adapter, immutable `struct si21xx_config`, embedded `struct dvb_frontend`, initialization flag, error counter mode, and ADC sampling rate `fs`.
- `serit_sp1511lhb_inittab[]` is the register initialization script used by `si21xx_init()`. It is a register/value list terminated by `0xff, 0xff`.
- Low-level helpers are `si21_writeregs()`, `si21_writereg()`, `si21_write()`, `si21_readreg()`, and `si21_readregs()`.
- Frontend callbacks are collected in `si21xx_ops`: `.init`, `.sleep`, `.write`, `.set_frontend`, DiSEqC operations, LNB voltage/tone operations, and statistics reads.
- `si21xx_attach()` is exported with `EXPORT_SYMBOL_GPL()` and is the entry point used by board drivers.

## Control Flow
Attach allocates `si21xx_state`, caches the config/I2C adapter, wakes the chip by clearing standby in `SYSTEM_MODE_REG`, reads revision register `0x00`, accepts only SI2109/SI2110 IDs (`0x14` or `0x04`), copies `si21xx_ops`, and returns the embedded frontend.

Initialization writes the whole `serit_sp1511lhb_inittab[]`, forces DVB QPSK system mode, and programs the transport stream interface as parallel, LSB-first, falling-edge, gapped-clock output.

Tuning is driven through `si21xx_set_frontend()`. It requires `SYS_DVBS`, derives a candidate ADC sample rate from a fixed allowable list, computes coarse/fine PLL tune words from `frequency` and `symbol_rate`, writes `PLL_DIVISOR_REG` through `FINE_TUNE_REG_H`, stores `state->fs`, and starts acquisition through `si21xx_setacquire()`. Acquisition writes symbol-rate registers, selects Viterbi FEC search bits from `fec_inner`, adjusts blind/QuickLock registers, and sets the acquisition-start bit.

Status/statistics callbacks read hardware lock, AGC, BER/SNR, and uncorrected block registers. DiSEqC paths write or poll the LNB control/FIFO registers and use jiffies-based idle timeouts.

## Dependencies
This file depends on Linux I2C transfer primitives, DVB core frontend types and enums, jiffies/time helpers, sleeps, `do_div` support, and `si21xx.h` for public config/attach declarations. It relies heavily on SI21xx register constants defined locally.

## Integration Points
Board drivers call `si21xx_attach()` with a demod I2C address and adapter, then may use the public inline `si21xx_writeregister()` from the header. The DVB core calls the registered `dvb_frontend_ops` for tuning, status polling, DiSEqC, and power management. LNB control is integrated directly in the demod rather than through a separate SEC device.

## Risks
- I2C read helper `si21_readreg()` returns `b1[0]` even after transfer failure, so callers cannot distinguish a failed read from value `0`.
- `si21xx_setacquire()` indexes `coderates[crate]` without local range validation; it assumes DVB core passes valid `enum fe_code_rate` values.
- Sample-rate selection and frequency math use integer scaling and fixed assumptions (`lnb_lo = 0`, IF limits, uncertainty), which may be fragile for unsupported boards or nonstandard plans.
- `initialised` is cleared in sleep but not used to suppress redundant init in the current code.
- Error mode handling only returns BER or uncorrected blocks depending on `state->errmode`, which is initialized to BER and not changed locally.

## Test and Build Signals
Expected build signal is successful compilation with `CONFIG_DVB_SI21XX` enabled and no missing DVB/I2C symbols. Runtime smoke signals are successful `si21xx_attach()` revision detection, init-table I2C writes without `-EREMOTEIO`, `set_frontend` accepting only `SYS_DVBS`, and lock progression through `FE_HAS_SIGNAL`, `FE_HAS_CARRIER`, `FE_HAS_VITERBI`, `FE_HAS_SYNC`, and `FE_HAS_LOCK`. DiSEqC test coverage should exercise master command FIFO writes, mini-burst idle waits, tone on/off, and 13/18 V voltage register changes.
