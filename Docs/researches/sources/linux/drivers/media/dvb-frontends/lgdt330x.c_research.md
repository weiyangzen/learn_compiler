# Research: sources/linux/drivers/media/dvb-frontends/lgdt330x.c

## Purpose
Implements support for LGDT3302 and LGDT3303 ATSC 8VSB/QAM demodulators. It provides an I2C client driver plus a legacy `lgdt330x_attach()` wrapper that creates an I2C device and returns the associated DVB frontend.

## Important APIs and Data Structures
`struct lgdt330x_state` stores the client, copied config, frontend, cached modulation/frequency, SNR, uncorrected blocks, and stats throttle timestamp. Helpers `i2c_write_demod_bytes()` and `i2c_read_demod_bytes()` implement register access. Separate `dvb_frontend_ops` tables for LGDT3302 and LGDT3303 share tuning and metrics callbacks but use chip-specific status readers.

## Control Flow
Probe allocates state, copies platform data, chooses the ops table by `demod_chip`, verifies I2C communication, and exposes `get_dvb_frontend`. Init writes chip-specific register tables and resets. `lgdt330x_set_parameters()` changes modulation mode, optionally calls board PLL input selection, sets TS parameters, tunes the RF tuner, caches frequency, and resets. Status callbacks derive signal/carrier/sync/lock from AGC, carrier, and IRQ/register bits, then throttle SNR and block-counter updates to once per second.

## Dependencies
Depends on Linux I2C client APIs, DVB frontend core, jiffies/time helpers, `lgdt330x.h`, and `lgdt330x_priv.h`. Board callbacks may provide RF-input selection and TS setup.

## Integration Points
Bridge drivers call `lgdt330x_attach()` with a demod address and config. DVB core drives `.init`, `.set_frontend`, `.read_status`, `.read_snr`, and `.read_ucblocks`. Tuner callbacks are invoked through `fe->ops.tuner_ops`.

## Risks
LGDT3302 and LGDT3303 status semantics diverge, so register interpretation errors can create false lock reporting. Several comments mark uncertain tune settings and block-count basis. The release path unregisters the I2C device, so ownership expectations must match the legacy attach wrapper. Modulation cache shortcuts can skip reprogramming if caller state is stale.

## Test and Build Signals
Build is controlled by `CONFIG_DVB_LGDT330X`, `module_i2c_driver(lgdt330x_driver)`, and `EXPORT_SYMBOL_GPL(lgdt330x_attach)`. Useful runtime signals are probe success, correct LGDT3302/3303 ops selection, lock on VSB/QAM, and monotonic DVB stats counters under polling.
