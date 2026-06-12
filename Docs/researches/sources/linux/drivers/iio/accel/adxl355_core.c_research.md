# Research: sources/linux/drivers/iio/accel/adxl355_core.c

## Purpose
`adxl355_core.c` implements the shared IIO driver for ADXL355 and ADXL359 low-noise 3-axis accelerometers. It validates and resets the device, exposes acceleration and temperature channels, controls output data rate and high-pass filter frequency, handles calibration bias, provides optional data-ready triggers, and supports triggered buffered sampling.

## Important APIs/Data Structures
- Register macros define identity, status, FIFO, temperature, axis data, offset, filter, range, power, reset, and shadow-register addresses.
- Exported `adxl355_readable_regs_tbl` and `adxl355_writeable_regs_tbl` constrain regmap access.
- `adxl35x_chip_info[]` stores per-variant names, part IDs, acceleration scales, and temperature offsets.
- `enum adxl355_op_mode`, `enum adxl355_odr`, and `enum adxl355_hpf_3db` describe operating mode, output data rate, and high-pass filter selections.
- `struct adxl355_data` stores chip info, regmap, device, op-mode mutex, current filter settings, calibration bias cache, computed HPF frequency table, optional trigger, and aligned transfer/buffer storage.
- `adxl355_channels[]` declares X/Y/Z 20-bit big-endian acceleration channels, temperature, and timestamp.
- `adxl355_info` wires raw read/write and available-value callbacks.
- `adxl355_trigger_ops` controls the DRDY trigger state.
- `adxl355_core_probe()` is exported to bus frontends.

## Control Flow
Probe allocates an IIO device, initializes private state in standby mode, configures channel metadata and scan masks, and calls `adxl355_setup()`. Setup verifies ADI and MEMS IDs, reads the part ID, snapshots shadow registers, repeatedly performs a software reset until post-reset shadow registers match, disables data-ready output by default, computes the HPF frequency table, and enters measurement mode. Probe then installs a triggered buffer. If firmware provides a `DRDY` IRQ, it allocates and registers an IIO trigger, requests the IRQ with `iio_trigger_generic_data_rdy_poll`, and attaches the trigger to the IIO device before final registration.

Raw reads fetch temperature or 24-bit axis data via regmap bulk reads, convert axis data to signed 20-bit values, return acceleration scale, temperature scale/offset, cached calibration bias, current sample frequency, or current HPF 3 dB frequency. Writes select an ODR or HPF value from available tables, or clamp and write calibration bias. ODR, HPF, and calibration changes take the device to standby under a mutex, perform register updates, and restore measurement mode. Triggered-buffer handling reads X/Y/Z 24-bit samples and temperature into an aligned scan buffer and pushes the sample with timestamp.

## Dependencies
- IIO core, trigger, triggered buffer, trigger consumer, and buffer APIs.
- Regmap access supplied by I2C/SPI frontends.
- Firmware IRQ lookup by name `DRDY`.
- Linux math64, bitfield, units, unaligned access, mutex, and device-managed allocation helpers.

## Integration Points
- Called by `adxl355_i2c.c` and `adxl355_spi.c`.
- Exports `adxl355_core_probe()`, access tables, and chip metadata under namespace `IIO_ADXL355`.
- Built as `adxl355_core.o` when a bus frontend selects `CONFIG_ADXL355`.
- Exposes IIO direct-mode reads plus optional triggered-buffer capture through a device-owned DRDY trigger.

## Risks
- Setup requires shadow-register equality after reset; hardware or bus issues can cause repeated reset failure.
- The part-ID warning currently compares against the ADXL355 constant rather than using `chip_info->part_id`, which is notable for ADXL359 maintenance.
- ODR/HPF/calibration writes must restore measurement mode after failed intermediate operations; error paths attempt this but can still leave hardware state uncertain if restoration fails.
- Shared transfer/buffer storage is protected by `lock`; direct reads and triggered buffer reads must maintain this discipline.
- Trigger availability depends entirely on firmware naming the IRQ `DRDY`.

## Test/Build Signals
- Requires `CONFIG_ADXL355_I2C` or `CONFIG_ADXL355_SPI`, which select buffer and triggered-buffer support.
- Build should export namespace `IIO_ADXL355` symbols and produce `adxl355_core`.
- Probe testing should cover ID validation, shadow-register reset loop, DRDY-present and DRDY-absent configurations, and triggered-buffer setup.
- Runtime checks should include raw acceleration and temperature reads, scale/offset reads, ODR and HPF available lists and writes, calibration-bias writes, and timestamped triggered-buffer samples.
