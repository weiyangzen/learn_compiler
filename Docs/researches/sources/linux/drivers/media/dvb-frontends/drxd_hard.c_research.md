# Research: sources/linux/drivers/media/dvb-frontends/drxd_hard.c

## Purpose
Main Linux DVB frontend implementation for Micronas DRX3975D-A2 and DRX397xD-B1 DVB-T demodulators. It probes the chip over I2C, loads firmware/microcode and register tables, configures AGC/MPEG output/I2C bridge behavior, tunes DVB-T channels, and exposes standard `dvb_frontend_ops`.

## Important APIs/Data Structures
- `struct drxd_state` owns the frontend, copied `drxd_config`, I2C adapter, firmware buffer, mutex, clock state, AGC/noise calibration settings, selected table pointers, chip revision flags, diversity flags, and cached DVB properties.
- Low-level I2C helpers: `i2c_write()`, `i2c_read()`, `Read16()`, `Read32()`, `Write16()`, `Write32()`, `WriteBlock()`, and `WriteTable()`.
- Firmware/control helpers: `load_firmware()`, `DownloadMicrocode()`, `HI_Command()`, `HI_CfgCommand()`, `HI_ResetCommand()`, `SC_SendCommand()`, and `SC_ProcStartCommand()`.
- Initialization helpers: `SetDeviceTypeId()`, `CDRXD()`, `DRXD_init()`, `InitFE()`, `InitFT()`, `InitCP()`, `InitCE()`, `InitEQ()`, `InitEC()`, `InitSC()`, and `InitAtomicRead()`.
- DVB callbacks include `drxd_attach()`, `drxd_init()`, `drxd_set_frontend()`, `drxd_read_status()`, `drxd_read_signal_strength()`, `drxd_sleep()`, and `drxd_i2c_gate_ctrl()`.

## Control Flow
Probe starts in `drxd_attach()`: allocate state, copy config, initialize the mutex, test an I2C read, disable MPEG output, seed configuration with `CDRXD()`, initialize HI enough for gate control, and return a DVB frontend. The first `.init` callback runs `DRXD_init()`, which identifies A2 vs B1, selects table pointers, loads the matching firmware file, resets HI/processors, configures clocks, loads atomic read/table data, downloads microcode, initializes FE/FT/CP/CE/EQ/EC/SC blocks, configures AGC, writes the driver version, stops output, and marks the device stopped.

Tuning runs through `drxd_set_frontend()`: cache DVB properties, stop any current demodulation, let the tuner set parameters, close the I2C gate, delay, and call `DRX_Start()`. `DRX_Start()` resets EC output data, initializes relevant processing blocks, restores AGC, translates DVB-T properties into SC parameters and demodulator registers, calculates bandwidth and frequency increments, starts SC lock tracking, restarts output control, optionally starts diversity, and marks the state started. Status reads call `DRXD_status()`, which maps demodulator/FEC/MPEG lock bits into DVB frontend status flags.

## Dependencies
- Linux kernel I2C, firmware, module, delay, mutex, allocation, and division APIs.
- DVB core types and operations from `<media/dvb_frontend.h>`.
- Public board configuration from `drxd.h`.
- Firmware tables and hardware constants from `drxd_firm.h` and `drxd_map_firm.h`.
- External firmware files named `drxd-a2-1.1.fw` and `drxd-b1-1.1.fw` are requested through `request_firmware()`.

## Integration Points
- Exported symbol `drxd_attach()` is the bridge-driver entry point declared in `drxd.h`.
- `fe->ops.tuner_ops.set_params()` integrates tuner programming into the demodulator tune sequence.
- `.i2c_gate_ctrl` maps DVB frontend gate requests to `DRX_ConfigureI2CBridge()` unless board config disables gate control.
- `config.osc_deviation` lets board code provide/persist oscillator deviation used by `DRXD_init()` and `CorrectSysClockDeviation()`.
- The static tables in `drxd_firm.c` are consumed through state table pointers so revision-specific setup can share common init functions.

## Risks
- Hardware access is timing-sensitive: retry loops use fixed counts, and many helper calls return `-1` rather than detailed kernel errno values.
- `load_firmware()` duplicates firmware into `state->microcode`, but `drxd_release()` only frees `state`; that creates a likely leak of the duplicated microcode buffer on release.
- `drxd_release()` does not release `state->fw` because the driver stores duplicated data instead of the firmware handle; ownership must remain clear if firmware handling changes.
- The code contains disabled atomic-read and operation-mode blocks, so comments may describe intended but inactive behavior.
- Table selection and register names mix A2 and B1 paths; using an unprefixed register macro in a B1 path may work only where the map intentionally aliases addresses.
- Signal quality, BER, SNR, and uncorrected block callbacks are minimal or stubbed, so userspace diagnostics are limited.

## Test/Build Signals
- Build signal: this file depends on all register macros, table externs, DVB frontend API fields, `kzalloc_obj`, and firmware APIs resolving.
- Probe signal: successful `drxd_attach()` performs an I2C read at register 0; failure logs `drxd: not found`.
- Firmware signal: missing `drxd-a2-1.1.fw` or `drxd-b1-1.1.fw` logs a firmware load failure and makes initialization fail.
- Tuning signal: successful `.set_frontend` followed by `.read_status` should move through demod, FEC, and MPEG lock bits to `FE_HAS_*` flags.
- Regression signal: I2C write errors from `write_chunk()`, SC command errors, invalid oscillator frequency logs, or lack of lock after table loading identify likely integration failures.
