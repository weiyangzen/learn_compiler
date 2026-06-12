# Research: sources/linux/drivers/media/dvb-frontends/dib3000mb_priv.h

## Purpose
This private header supplies the DiB3000MB demodulator implementation with state, register constants, helper macros, frontend enum encodings, and default register tables. It is not a public board API; it is the register map and tuning-data companion for `dib3000mb.c`.

## Important APIs/data structures
- `struct dib3000_state` stores the I2C adapter, copied `dib3000_config`, embedded `dvb_frontend`, timing offset state, and last tuned bandwidth/frequency.
- Macros `rd`, `wr`, `wr_foreach`, `set_or`, and `set_and` wrap `dib3000_read_reg()`/`dib3000_write_reg()` and table writes.
- DVB-T hardware value constants encode alpha, constellation, guard interval, transmission mode, hierarchy, FEC, DDS inversion, tuner-write enable/disable, output modes, and PID filtering.
- Register constants cover configuration, bandwidth/timing, lock/status, TPS, BER/PER/UNC, output/FIFO/PID, power/reset, tuner pass-through, and measurement registers.
- Static arrays define timing frequency values, impulse-noise presets, AGC gain defaults, phase-noise defaults, lock durations, AGC bandwidths, bandwidth-specific filter/timing values, and filter coefficients.

## Control flow
The header influences implementation control flow through macros. `wr(reg, val)` calls the low-level write function and returns `-EREMOTEIO` from the caller on failure. `wr_foreach(a, v)` iterates register and value arrays in parallel and writes each entry through `wr`.

The static tables are consumed during initialization and bandwidth setup in `dib3000mb.c`. Status and frontend-reporting callbacks use the register constants to decode lock and TPS state.

## Dependencies
- Included only after `dib3000.h` and the low-level read/write functions are available in `dib3000mb.c`.
- Uses `struct i2c_adapter`, `struct dvb_frontend`, `u16`, and DVB frontend enums/types through the including C file and public header.

## Integration points
- Tight private integration with `dib3000mb.c`; the macros depend on a local variable named `state`.
- The register constants define the ABI between the driver and DiB3000MB hardware.
- PID, FIFO, MPEG2 output, and tuner-pass constants support bridge-driver control exposed through `struct dib_fe_xfer_ops`.

## Risks
- Helper macros hide returns and require a `state` variable in scope. This can surprise maintainers and makes refactoring functions harder.
- Many static arrays live in a header. Including it from more than one C file would duplicate data and potentially create unused-symbol warnings; it is intended for a single implementation file.
- Register defaults are hardware magic values, so small edits can cause silent demod lock or transport-output regressions.
- The header shows duplicated macro lines in the inspected content for some early register definitions, which is harmless if identical but noisy and worth avoiding in future edits.

## Test/build signals
- Compile `dib3000mb.c` with warnings enabled to catch macro/type issues and duplicate/static data problems.
- Runtime validation is indirect: successful init, bandwidth programming, lock status, TPS decode, and PID/FIFO/tuner-pass behavior prove that the register definitions and tables match hardware expectations.
- Targeted tests should exercise write-failure paths because `wr` changes caller control flow.
