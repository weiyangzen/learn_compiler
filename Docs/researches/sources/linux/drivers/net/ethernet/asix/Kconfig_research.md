# Research: sources/linux/drivers/net/ethernet/asix/Kconfig

## Purpose
This Kconfig file exposes ASIX non-USB Ethernet support and the AX88796C SPI Ethernet driver options to the kernel configuration system.

## Important APIs/Data Structures
- `NET_VENDOR_ASIX` gates visibility of ASIX Ethernet options and defaults to enabled.
- `SPI_AX88796C` is a tristate option for AX88796C over SPI.
- `SPI_AX88796C_COMPRESSION` is a boolean default for SPI transfer compression.

## Control Flow
When `NET_VENDOR_ASIX` is enabled, users can select `SPI_AX88796C` if SPI and GPIOLIB are available. Selecting the driver also selects PHYLIB. The compression option appears only when `SPI_AX88796C` is enabled and sets the default module/global compression state consumed by the driver at probe.

## Dependencies
`SPI_AX88796C` depends on `SPI` and `GPIOLIB`, and selects `PHYLIB`. Compression depends on the AX88796C driver option.

## Integration Points
The symbols feed `sources/linux/drivers/net/ethernet/asix/Makefile`, where `CONFIG_SPI_AX88796C` builds the `ax88796c` module from main, ioctl, and SPI source files. `CONFIG_SPI_AX88796C_COMPRESSION` initializes the driver's `comp` variable.

## Risks
The compression option is only a default; runtime ethtool private flags can change per-interface behavior. Because the driver depends on GPIOLIB, platforms without GPIO descriptor support cannot build it even if reset GPIO is expected to be optional in some board designs.

## Test/Build Signals
Configuration tests are menu visibility, dependency resolution, and successful builds with `SPI_AX88796C=m/y`. Runtime signal for the compression symbol is the probe log reporting compression on or off.
