# Research: sources/linux/drivers/vfio/platform/Makefile

## Purpose
This Makefile maps the platform VFIO Kconfig symbols to their kernel objects. It separates common platform support, bus-specific frontend drivers, and optional reset handlers.

## Important APIs/data structures
The main composite objects are `vfio-platform-base-y`, `vfio-platform-y`, and `vfio-amba-y`. `vfio-platform-base-y` contains `vfio_platform_common.o` and `vfio_platform_irq.o`, which provide shared device, region, reset, and IRQ support.

## Control flow
When `CONFIG_VFIO_PLATFORM_BASE` is enabled, Kbuild links `vfio-platform-base.o` and descends into the `reset/` directory. `CONFIG_VFIO_PLATFORM` adds the generic `vfio-platform.o` wrapper. `CONFIG_VFIO_AMBA` adds `vfio-amba.o`.

## Dependencies
The file depends on the Kconfig selections in `drivers/vfio/platform/Kconfig` and reset driver symbols from `drivers/vfio/platform/reset/Kconfig`. It assumes common platform support is selected before bus-specific objects that call into it.

## Integration points
This Makefile is the build glue between the VFIO platform Kconfig menu and the C files `vfio_platform_common.c`, `vfio_platform_irq.c`, `vfio_platform.c`, and `vfio_amba.c`. The `reset/` subdirectory provides optional compatible-string reset modules.

## Risks
Adding a new bus wrapper without selecting `VFIO_PLATFORM_BASE` would produce unresolved references to common helpers. Reset support is tied to the base symbol, so reset modules are not built unless some platform VFIO frontend selects the base.

## Test/build signals
Build signals are the expected object names in the compile log: `vfio-platform-base.o` for the common layer, `vfio-platform.o` for generic platform support, `vfio-amba.o` for AMBA, and reset objects when their symbols are enabled.
