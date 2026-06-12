# Research: sources/linux/drivers/iio/accel/adxl372.c

## Purpose
This is the shared IIO core for Analog Devices ADXL371/ADXL372 high-g accelerometers. It supports raw acceleration reads, scale, ODR, bandwidth control, threshold events, optional FIFO buffered capture, and IIO triggers.

## Important APIs/data structures
`struct adxl372_chip_info` instances describe variant frequency tables, timer scales, maximum ODR, and FIFO support. `struct adxl372_state` stores chip info, regmap, IRQ, triggers, FIFO mode/format, ODR/bandwidth, event timing, interrupt mask state, watermark, buffers, and threshold mutex. Exported symbols include `adxl371_chip_info`, `adxl372_chip_info`, `adxl372_probe()`, and `adxl372_readable_noinc_reg()`.

## Control flow
Probe allocates an IIO device, initializes state, sets direct or buffered modes based on `fifo_supported`, runs setup, optionally creates triggered buffer/triggers, and registers the IIO device. Setup verifies device ID, soft-resets, enters standby, sets default activity/inactivity thresholds and timers, programs looped mode, ODR, bandwidth, and enters full-bandwidth measurement. The triggered handler reads status, pushes activity/inactivity events, drains FIFO on FIFO-full, optionally rearranges peak FIFO data, and notifies trigger completion.

## Dependencies
The core depends on Linux IIO, events, triggers, triggered buffers, regmap including no-increment reads, IRQ helpers, bitfield helpers, and `adxl372.h`. It relies on bus wrappers for regmap creation and chip-info selection.

## Integration points
I2C and SPI wrappers pass regmap, IRQ, and chip info into `adxl372_probe()`. IIO userspace sees accelerometer channels with raw/scale/sampling-frequency/low-pass controls, threshold event configuration, debugfs register access, and FIFO attributes when enabled. ADXL371 integrates through the same core but disables FIFO via chip info because of a documented silicon erratum.

## Risks
FIFO configuration must be done in standby and uses sample counts derived from selected scan masks. ADXL371 must not expose FIFO buffering because the code records a misalignment erratum. Bandwidth availability is constrained by ODR; invalid combinations can violate Nyquist assumptions. Interrupt mask state is cached in `st->int1_bitmask`, so out-of-band register writes can desynchronize event readback.

## Test/build signals
Build signals include namespace exports/imports and triggered buffer API compatibility. Runtime signals include successful ID check/reset, variant-specific frequency availability, direct raw reads, ODR/bandwidth writes, event enable/readback, and FIFO capture only for ADXL372-compatible chip info.
