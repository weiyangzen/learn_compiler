# Research: sources/linux/drivers/gpu/drm/panel/panel-samsung-s6e63m0-spi.c

## Purpose
This file is the SPI/MIPI-DBI transport wrapper for the shared Samsung S6E63M0 panel core. It initializes the DBI SPI bus and supplies DCS read/write callbacks for the common panel implementation.

## Important APIs/Data Structures
`s6e63m0_dbi_read_commands` lists the ID read commands allowed through DBI. `s6e63m0_spi_dcs_read()` wraps `mipi_dbi_command_read()`. `s6e63m0_spi_dcs_write()` writes the command and payload with `mipi_dbi_command_stackbuf()`. The SPI driver binds probe/remove to the common core.

## Control Flow
Probe allocates a `mipi_dbi`, initializes it with `mipi_dbi_spi_init()`, installs readable commands, then calls `s6e63m0_probe(dev, dbi, read_cb, write_cb, false)`. Remove simply calls `s6e63m0_remove()` for the SPI device.

## Dependencies
The wrapper depends on SPI core, DRM MIPI DBI helpers, DRM logging, delay helpers, and `panel-samsung-s6e63m0.h`.

## Integration Points
It binds to `samsung,s6e63m0` as an SPI driver named `panel-samsung-s6e63m0`. Passing `dsi_mode = false` causes the core to expose a DPI connector and use the non-DSI panel condition sequence.

## Risks
Transport allocation is devm-managed, but all panel lifecycle responsibilities are in the common core. DBI reads only work for commands whitelisted in `read_commands`, so missing IDs would break LCD type detection. The fixed 300-310 us delay after each write may be insufficient for some command sequences if the common core assumes longer transport latency.

## Test/Build Signals
Build requires SPI, DRM_MIPI_DBI, and the S6E63M0 core. Runtime signals include DBI SPI initialization success, readable MTP ID commands, common core panel registration, and correct DPI connector behavior from `dsi_mode = false`.
