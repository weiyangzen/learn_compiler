# Research: sources/linux/drivers/media/dvb-frontends/dib3000mb.c

## Purpose
This file implements the DiBcom 3000M-B DVB-T demodulator driver. It provides I2C register access, chip detection, demod initialization, frontend tuning, TPS/status/metric reads, sleep, PID/FIFO/tuner-pass controls, and the exported `dib3000mb_attach()` function that returns a DVB frontend and fills bridge transfer operations.

## Important APIs/data structures
- `struct dib3000_state` is defined in `dib3000mb_priv.h` and stores the I2C adapter, copied config, embedded DVB frontend, timing compensation fields, and last tuned bandwidth/frequency.
- `dib3000_read_reg()` and `dib3000_write_reg()` implement 16-bit register access over I2C using the configured demod address.
- `dib3000mb_fe_init()` writes the large default register program: power, reset, clocks, DDS, timing, impulse noise, AGC, lock masks, bandwidth defaults, output/FIFO/PID defaults, mobile algorithm, and filter coefficients.
- `dib3000mb_set_frontend()` maps DVB property-cache values to demod register values for bandwidth, FFT, guard, inversion, modulation, hierarchy, FEC, and autosearch sequencing.
- `dib3000mb_ops` exposes the DVB frontend callbacks, and `dib3000mb_attach()` validates manufacturer/device IDs before returning the embedded frontend.
- Transfer helpers `dib3000mb_pid_control()`, `dib3000mb_fifo_control()`, `dib3000mb_pid_parse()`, and `dib3000mb_tuner_pass_ctrl()` are installed into `struct dib_fe_xfer_ops`.

## Control flow
Attach allocates state, copies config, reads `DIB3000_REG_MANUFACTOR_ID` and `DIB3000_REG_DEVICE_ID`, requires the DiBcom vendor id and `DIB3000MB_DEVICE_ID`, copies `dib3000mb_ops`, stores demod-private state, and fills the bridge transfer operations.

Initialization powers the chip, resets internal blocks, writes default control tables from `dib3000mb_priv.h`, configures MPEG2/FIFO/PID behavior, and leaves output mode in slave/FIFO-oriented defaults.

Tuning optionally calls the tuner `.set_params` first, then closes any I2C gate. It programs bandwidth-specific timing/bandwidth tables, maps requested DVB-T parameters to hardware values, and handles `*_AUTO` modes by setting a search sequence and polling auto-search IRQ/status through `dib3000_search_status()`. The file maintains `last_tuned_bw`, `last_tuned_freq`, and timing offset fields for compensation.

Status and metrics are direct register reads. `read_status()` maps AGC, carrier, Viterbi, and TS sync registers to `FE_HAS_*`; `get_frontend()` decodes TPS registers back to DVB properties; BER, signal strength, SNR, and uncorrected blocks are computed from demod counters and power registers.

## Dependencies
- Linux module/init/delay/string/slab APIs and DVB frontend APIs.
- `dib3000.h` for public attach/config/transfer contracts.
- `dib3000mb_priv.h` for state, register constants, packed default tables, frontend value constants, and helper macros `rd`, `wr`, and `wr_foreach`.
- An external tuner may be attached through `fe->ops.tuner_ops` and is invoked from the demod tune path.

## Integration points
- Exported symbol: `dib3000mb_attach()`.
- Returned frontend is owned by the DVB bridge/core and released through `.release`.
- `struct dib_fe_xfer_ops` lets bridge code control PID filtering, FIFO, and tuner pass-through without knowing register addresses.
- The demod tune path integrates with a tuner through `fe->ops.tuner_ops.set_params` and optional `i2c_gate_ctrl`.

## Risks
- Register reads log but still return the read buffer value on I2C failure, often zero, so failure can look like an unlocked or default state.
- The private header macros return immediately from the current function on write failure, making control flow non-obvious and function return values dependent on macro context.
- Autosearch and parameter mapping are sensitive to DVB enum assumptions; unsupported auto combinations or bandwidth values can return errors or no-channel results.
- Several defaults are magic register tables with limited inline explanation, so changes require hardware/regression validation.
- The TPS FEC decode maps `DIB3000_FEC_5_6` to `FEC_4_5` in the visible code, which is a potential compatibility risk to investigate before relying on reported code rate.

## Test/build signals
- Build requires `CONFIG_DVB_DIB3000MB` and the private register header.
- Attach success depends on manufacturer id `0x01b3` and device id `0x3000`.
- Runtime health is shown by init completing, tune returning zero, `read_status()` reaching `FE_HAS_LOCK`, and plausible TPS/BER/SNR/strength values.
- Regression coverage should include bad I2C id attach failure, 6/7/8 MHz bandwidths, auto and fixed tune modes, tuner callback interaction, PID/FIFO/tuner-pass operations, and sleep/power-down behavior.
