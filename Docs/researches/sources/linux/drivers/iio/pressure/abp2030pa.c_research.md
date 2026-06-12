# Research: sources/linux/drivers/iio/pressure/abp2030pa.c

## Purpose
This is the common IIO core for Honeywell ABP2 pressure and temperature sensors. It implements conversion sequencing, pressure-range configuration, scale/offset calculation, direct reads, and triggered-buffer capture independent of I2C or SPI transport.

## Important APIs/Data Structures
- `struct abp2_data` from `abp2030pa.h` carries bus ops, buffers, pressure limits, transfer-function bounds, completion, IRQ, and scan data.
- `struct abp2_ops` abstracts bus-specific `read` and `write` methods.
- `abp2_triplet_variants` and `abp2_range_config` map Honeywell pressure triplets to pascal ranges.
- `abp2_channels` exposes 24-bit pressure, 24-bit temperature, and timestamp channels.
- `abp2_common_probe()` is the exported transport entry point.

## Control Flow
Transport drivers call `abp2_common_probe()`, which enables `vdd`, reads either `honeywell,pressure-triplet` or explicit `honeywell,pmin-pascal`/`honeywell,pmax-pascal`, computes pressure scale and offset from transfer-function A, optionally requests an EOC IRQ, sets up a triggered buffer, and registers the IIO device. Each measurement writes the sync command, waits for IRQ completion or a fixed delay, reads a NOP response packet, validates status, then exposes pressure and temperature raw values from the response bytes.

## Dependencies
- IIO core, triggered buffers, completions, IRQs, regulators, device properties, and 64-bit math helpers.
- Bus transfers are provided by `abp2030pa_i2c.c` or `abp2030pa_spi.c`.
- Exports `abp2_common_probe` in namespace `IIO_HONEYWELL_ABP2030PA`.

## Integration Points
- Hidden `CONFIG_ABP2030PA` core is selected by I2C/SPI Kconfig symbols.
- Device properties integrate with firmware bindings for range and supply.
- Buffered mode pushes pressure/temp pairs using the fixed scan mask `0x3`.

## Risks
- The core supports only transfer function A; `data->function` is not populated from firmware, so extensions need explicit validation.
- Status validation treats unexpected bytes and latch-up symptoms as I/O errors; board-level signal integrity can appear as driver failures.
- IRQ and non-IRQ paths have different completion timing assumptions.
- Pressure scale/offset math relies on valid, nonzero range and transfer bounds.

## Test/Build Signals
- Build the core with either `CONFIG_ABP2030PA_I2C` or `CONFIG_ABP2030PA_SPI`.
- Probe tests should cover triplet-based and explicit pmin/pmax configuration, invalid ranges, missing `vdd`, and optional IRQ.
- Runtime tests should read raw/scale/offset for both channels and exercise triggered buffers.
