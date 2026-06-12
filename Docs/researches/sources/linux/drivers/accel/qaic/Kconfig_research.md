# Research: sources/linux/drivers/accel/qaic/Kconfig

## Purpose
This `Kconfig` entry exposes the QAIC DRM accelerator driver as the `DRM_ACCEL_QAIC` build option.

## Important APIs/data structures
- Config symbol: `DRM_ACCEL_QAIC`.
- Build dependencies: `DRM_ACCEL`, `PCI`, `HAS_IOMEM`, `MHI_BUS`.
- Selected helper features: `CRC32` and `WANT_DEV_COREDUMP`.
- Help text documents the module name `qaic` and the driver’s user-visible scope.

## Control flow
- There is no runtime flow; the file controls whether the QAIC driver sources are compiled and linked.
- Selecting this symbol enables the Makefile stanza that builds `qaic.o` from its component objects.

## Dependencies
- Depends on the DRM accelerator framework and MHI bus support in addition to standard PCI/MMIO support.
- Selects CRC and device-coredump support because the driver’s protocol and recovery paths rely on them.

## Integration points
- Ties directly into `sources/linux/drivers/accel/qaic/Makefile`.
- The selected options align with structures and recovery hooks declared in `qaic.h` and `mhi_controller.c`.

## Risks
- Kconfig dependency drift can make the driver compile in environments lacking required MHI or DRM pieces.
- The `select WANT_DEV_COREDUMP` choice broadens subsystem coupling and assumes the rest of the QAIC sources actually wire coredumps correctly.

## Test/build signals
- Primary signal is configurability: `make menuconfig` should expose the option only when the dependency set is satisfied.
- Build validation should cover both built-in and module (`qaic.ko`) configurations.
