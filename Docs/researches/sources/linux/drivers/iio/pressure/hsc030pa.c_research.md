# Research: sources/linux/drivers/iio/pressure/hsc030pa.c

## Purpose
This file is the common IIO core for Honeywell HSC/SSC TruStability pressure and temperature sensors. It provides pressure triplet/range parsing, transfer-function scaling, direct reads, and triggered-buffer capture while leaving bus reads to transport-specific callbacks.

## Important APIs/Data Structures
- `hsc_func_spec` defines output count ranges for transfer functions A, B, C, and F.
- `hsc_triplet_variants` and `hsc_range_config` map Honeywell pressure triplet strings to pascal ranges.
- `struct hsc_data` from `hsc030pa.h` stores device state, callback, pressure limits, transfer-function output bounds, scale/offset, scan data, and raw buffer.
- `hsc_channels` exposes 14-bit pressure, 11-bit temperature, and timestamp scan channels.
- `hsc_common_probe()` is the exported entry point for bus wrappers.

## Control Flow
Bus wrappers call `hsc_common_probe()` with a receive callback. Probe reads `honeywell,transfer-function`, parses `honeywell,pressure-triplet` or explicit pmin/pmax for `NA` triplets, enables `vdd`, calculates pressure scale and offset, sets up triggered buffers, and registers the IIO device. Reads call the receive callback, validate status bits, extract pressure/temp bitfields from the 4-byte frame, and return raw or scale/offset data. Triggered capture copies the two 16-bit channel fields into the scan buffer and pushes a timestamped sample.

## Dependencies
- IIO core, triggered buffers, regulators, firmware properties, bitfield helpers, 64-bit math, and unaligned access helpers.
- Bus transport files provide `hsc_recv_fn`.
- Exports `hsc_common_probe` in namespace `IIO_HONEYWELL_HSC030PA`.

## Integration Points
- Built as the common `hsc030pa.o` module selected by I2C/SPI transport symbols.
- Shares the same pressure-triplet binding style as other Honeywell pressure drivers.
- Buffered mode integrates with generic IIO triggers.

## Risks
- Transfer function and triplet properties are required and must match the physical part.
- Invalid status bits return `-EAGAIN`, so consumers may need retry behavior.
- Pressure offset is returned as `IIO_VAL_INT_PLUS_MICRO`; precision depends on intermediate scaling.
- Bus callbacks must deliver exactly the expected 4-byte frame in sensor byte order.

## Test/Build Signals
- Build requires `CONFIG_HSC030PA` plus at least one transport in the larger tree.
- Runtime tests should cover all transfer-function values, `NA` explicit ranges, invalid triplets, direct raw reads, and triggered buffers.
