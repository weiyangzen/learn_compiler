# Research: sources/linux/drivers/pnp/Kconfig

## Purpose
This file defines the top-level Linux Plug and Play configuration menu and includes protocol-specific configuration for ISA PnP, PnPBIOS, and PNPACPI.

## Important APIs/data structures
- `PNP` is a bool menuconfig depending on `HAS_IOMEM` and either `ISA` or `ACPI`.
- `PNP_DEBUG_MESSAGES` controls whether debug message code is built and is enabled by default under `PNP`.
- The file sources `drivers/pnp/isapnp/Kconfig`, `drivers/pnp/pnpbios/Kconfig`, and `drivers/pnp/pnpacpi/Kconfig` inside the `if PNP` block.

## Control flow
There is no runtime flow. Configuration first enables/disables the core PNP subsystem, then exposes the protocol choices only when PNP is enabled.

## Dependencies
The top-level dependency reflects that this subsystem needs I/O memory and either ISA or ACPI discovery paths.

## Integration points
The selected symbols drive `drivers/pnp/Makefile` and the per-protocol Makefiles. The debug symbol controls the `pnp_dbg()` macro in `base.h` and the `pnp.debug` module parameter in `core.c`.

## Risks
Overly broad defaults can enable legacy probing on platforms where it is not useful, while missing `PNP` disables protocol discovery and may affect legacy serial/parallel/system devices.

## Test/build signals
Config tests should show the protocol menus only under `CONFIG_PNP=y`. With `CONFIG_PNP_DEBUG_MESSAGES=y`, `pnp.debug` should be accepted and debug messages should be compiled in.
