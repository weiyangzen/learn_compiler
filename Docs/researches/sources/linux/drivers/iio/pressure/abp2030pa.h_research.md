# Research: sources/linux/drivers/iio/pressure/abp2030pa.h

## Purpose
This header defines the shared ABI between the Honeywell ABP2 common core and its I2C/SPI transport wrappers. It centralizes data storage, transfer callbacks, packet sizing, and the exported common probe prototype.

## Important APIs/Data Structures
- `ABP2_MEASUREMENT_RD_SIZE` defines the 7-byte measurement packet size.
- `enum abp2_func_id` currently declares `ABP2_FUNCTION_A`.
- `struct abp2_data` stores device pointer, bus ops, pressure calibration parameters, IRQ/completion state, scan buffer, and aligned TX/RX buffers.
- `struct abp2_ops` supplies transport-specific `read` and `write` callbacks.
- `abp2_common_probe()` is the function transport drivers call.

## Control Flow
The header has no runtime control flow. It shapes the control flow by requiring transports to populate `struct abp2_ops` and call the common probe with a device, ops table, and optional IRQ.

## Dependencies
- Linux completion and type definitions.
- IIO type definitions for `aligned_s64` and DMA-aligned buffer constraints.
- The implementation exports/imports symbols under `IIO_HONEYWELL_ABP2030PA`.

## Integration Points
- Included by `abp2030pa.c`, `abp2030pa_i2c.c`, and `abp2030pa_spi.c`.
- Connects bus wrappers to the common core without exposing chip-specific tables to transports.
- Scan layout in this header must match `abp2_channels` in the core.

## Risks
- Buffer size or scan-layout changes must be synchronized across all bus ops and the triggered handler.
- `function` currently has a single enum value; adding transfer functions requires updating both the header and core validation/math.
- TX/RX buffer alignment is important for DMA-safe bus controllers.

## Test/Build Signals
- Header correctness is validated by compiling all three ABP2 objects together.
- Namespace import/link errors in bus modules indicate header/core export drift.
- Any struct layout changes should be tested through direct reads and buffered reads on both I2C and SPI paths.
