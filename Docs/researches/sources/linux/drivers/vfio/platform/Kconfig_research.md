# Research: sources/linux/drivers/vfio/platform/Kconfig

## Purpose
This Kconfig file defines the menu and top-level configuration switches for VFIO support of non-PCI platform and AMBA devices. It gates the platform VFIO subsystem to ARM, ARM64, or compile-test builds and wires reset driver configuration into a nested menu.

## Important APIs/data structures
The key symbols are `VFIO_PLATFORM_BASE`, `VFIO_PLATFORM`, and `VFIO_AMBA`. `VFIO_PLATFORM_BASE` is an internal tristate selected by the user-visible platform and AMBA drivers and selects `VFIO_VIRQFD`. `VFIO_PLATFORM` enables generic platform device VFIO support. `VFIO_AMBA` enables deprecated AMBA support and depends on `ARM_AMBA` or `COMPILE_TEST`.

## Control flow
Kconfig evaluation exposes a "VFIO support for platform devices" menu only when the architecture or compile-test condition is satisfied. Selecting `VFIO_PLATFORM` or `VFIO_AMBA` selects `VFIO_PLATFORM_BASE`, which in turn makes the common base objects and reset submenu relevant. The reset submenu sources `drivers/vfio/platform/reset/Kconfig` only under `VFIO_PLATFORM_BASE`.

## Dependencies
The menu depends on `ARM || ARM64 || COMPILE_TEST`. `VFIO_PLATFORM_BASE` selects `VFIO_VIRQFD`, tying platform IRQ masking/unmasking eventfd support to the common base. AMBA support additionally depends on `ARM_AMBA || COMPILE_TEST`.

## Integration points
These symbols are consumed by `drivers/vfio/platform/Makefile` to build `vfio-platform-base.o`, `vfio-platform.o`, `vfio-amba.o`, and reset subdirectory objects. They also control whether reset drivers can be configured.

## Risks
The AMBA path is explicitly deprecated and may be removed later. `VFIO_PLATFORM_BASE` is not user-visible, so missing selects from new bus-specific platform VFIO drivers would silently omit common infrastructure. The architecture gate means non-ARM platform VFIO experiments need `COMPILE_TEST` unless Kconfig is extended.

## Test/build signals
Expected build signals are visibility of `VFIO_PLATFORM` and `VFIO_AMBA` in menuconfig on ARM/ARM64 or compile-test builds, automatic selection of `VFIO_VIRQFD`, and successful descent into the reset driver Kconfig menu when `VFIO_PLATFORM_BASE` is selected.
