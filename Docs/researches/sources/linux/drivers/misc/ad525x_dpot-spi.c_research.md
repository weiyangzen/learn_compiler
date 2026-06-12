# Research: sources/linux/drivers/misc/ad525x_dpot-spi.c

## Purpose
This file is the SPI bus adapter for the Analog Devices AD525x digital potentiometer family. It implements the shared core's abstract bus operations with SPI transfers, registers an SPI driver, and maps SPI device names to core chip IDs.

## Important APIs/Data Structures
- `write8()`, `write16()`, and `write24()` send one-, two-, and three-byte SPI write frames.
- `read8()`, `read16()`, and `read24()` perform SPI reads, with the register-command write issued before multi-byte reads.
- `bops` is the `struct ad_dpot_bus_ops` table used by the shared core.
- `ad_dpot_spi_probe()` builds `struct ad_dpot_bus_data` and calls `ad_dpot_probe()`.
- `ad_dpot_spi_remove()` calls `ad_dpot_remove()`.
- `ad_dpot_spi_id[]` maps SPI device names such as `ad5160`, `ad5206`, `ad5235`, `ad5293`, `ad8403`, and `ad5271` to core chip IDs.

## Control Flow
The SPI core matches a device against `ad_dpot_spi_id[]` and invokes probe. Probe fills bus data with the `spi_device` pointer and the SPI bus-ops table, then passes that data, the matched chip ID, and matched name to the shared AD525x core. Reads and writes later flow from the core through `bops` into SPI helper functions. Remove delegates teardown to the core.

## Dependencies
- Linux SPI and module APIs.
- Local `"ad525x_dpot.h"` for bus abstractions, chip IDs, and shared probe/remove entry points.
- Built by the misc Makefile under `CONFIG_AD525X_DPOT_SPI`, which depends on the AD525x core and `SPI_MASTER`.

## Integration Points
- Kconfig documents this module as `ad525x_dpot-spi`, and the Makefile builds `ad525x_dpot-spi.o`.
- `MODULE_DEVICE_TABLE(spi, ad_dpot_spi_id)` and `MODULE_ALIAS("spi:ad_dpot")` support module autoloading.
- The shared core interprets chip capabilities and exports userspace controls; this file is only the transport layer.

## Risks
- `read16()` and `read24()` ignore the return value from the preceding command write, so a failed command phase can be hidden until the following read fails or returns invalid data.
- SPI framing is hard-coded as big-endian-style byte arrays for 16- and 24-bit operations; devices with different command timing or chip-select behavior depend on the SPI controller honoring simple `spi_write()` then `spi_read()` sequences.
- The ID table must match the shared core's chip definitions to avoid wrong wiper/register handling.

## Test/Build Signals
- Build signal is successful compilation with `CONFIG_AD525X_DPOT_SPI`.
- Runtime binding should call `ad_dpot_probe()` with the expected SPI device ID.
- Hardware validation should exercise one-, two-, and three-byte operations, especially read paths that require a command write followed by a read.
