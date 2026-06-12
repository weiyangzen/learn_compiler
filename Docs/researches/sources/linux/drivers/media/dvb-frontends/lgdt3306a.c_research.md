# Research: sources/linux/drivers/media/dvb-frontends/lgdt3306a.c

## Purpose
Implements the LG Electronics LGDT3306A ATSC 8VSB and ITU-T J.83 Annex B QAM demodulator driver. It exposes a `dvb_frontend` either through the legacy `lgdt3306a_attach()` entrypoint or through an I2C client driver with an I2C mux adapter for the downstream tuner.

## Important APIs and Data Structures
Key state is `struct lgdt3306a_state`, which stores the I2C adapter, immutable config, cached frequency/modulation, SNR, frontend, and optional `i2c_mux_core`. The frontend ops table advertises `SYS_ATSC` and `SYS_DVBC_ANNEX_B` and wires init, sleep, tune/search, set/get frontend, metrics, I2C gate, TS bus control, and release callbacks. Internal enums model lock, never-lock, detected modulation, and lock-check types.

## Control Flow
`lgdt3306a_init()` programs clocking, ADC, inversion, PLL, AGC defaults, MPEG output, then sleeps the demod. `lgdt3306a_set_parameters()` powers up, optionally tunes the RF tuner, configures modulation, AGC, IF, MPEG polarity, enables TS output, and soft-resets. Status reads poll never-lock and modulation-specific VSB/QAM lock paths, update CNR when synchronized, and expose legacy BER/strength/ucblocks. Probe copies platform data, attaches, creates a tuner I2C mux, and returns frontend/mux pointers through config.

## Dependencies
Depends on Linux I2C, I2C mux, module infrastructure, DVB frontend core, and the companion public header `lgdt3306a.h`. It relies on tuner callbacks in `fe->ops.tuner_ops` and on board platform data for IF frequencies, clock, TS mode, polarity, and repeater behavior.

## Integration Points
Board drivers call `lgdt3306a_attach()` or instantiate the I2C driver with `struct lgdt3306a_config`. DVB core calls frontend ops during tuning and stats polling. Tuner access is mediated through `i2c_gate_ctrl` or the mux adapter exported through `config->i2c_adapter`.

## Risks
Hardware identification is heuristic because there is no explicit chip ID; failed bit checks warn but do not abort in the disabled `#if 0` paths. The register programming is large, timing-sensitive, and split by modulation and crystal frequency. BER and uncorrected block reporting include FIXME comments about scaling and wrapping. Incorrect IF, inversion, MPEG polarity, or mux setup can create silent no-lock failures.

## Test and Build Signals
Build coverage comes from `CONFIG_DVB_LGDT3306A`, `module_i2c_driver(lgdt3306a_driver)`, and `EXPORT_SYMBOL_GPL(lgdt3306a_attach)`. Runtime confidence requires successful I2C probing, frontend registration, tuner mux access, lock acquisition on VSB/QAM, and stable CNR/BER/ucblocks polling.
