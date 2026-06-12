# Research: sources/linux/drivers/parisc/Kconfig

## Purpose
`Kconfig` defines PA-RISC bus and platform driver configuration options. It controls availability of GSC/HSC/VSC buses, HP-PB, CCIO IOMMU, LASI, WAX, ISA, Dino PCI bridge, LBA PCI support, IOSAPIC, SBA IOMMU, SuperIO, chassis display/warning support, and PDC stable storage.

## Important APIs and Data Structures
- This file does not define C APIs; its important units are Kconfig symbols.
- Bus symbols: `GSC`, `HPPB`, `IOMMU_CCIO`, `GSC_LASI`, `GSC_WAX`, `ISA`, `GSC_DINO`, `PCI_LBA`, `IOSAPIC`, and `IOMMU_SBA`.
- Platform driver symbols: `SUPERIO`, `CHASSIS_LCD_LED`, `PDC_CHASSIS`, `PDC_CHASSIS_WARN`, and `PDC_STABLE`.
- Key dependency/select behavior: `GSC` selects `HAVE_EISA` and `HAS_IOPORT`; `HPPB`, `IOMMU_CCIO`, `GSC_LASI`, and `GSC_WAX` depend on `GSC`; `GSC_DINO` depends on `PCI && GSC`; `PCI_LBA` depends on `PCI`; `IOSAPIC` and `IOMMU_SBA` default to `PCI_LBA`; `PDC_STABLE` is tristate and depends on `SYSFS`.

## Control Flow
- The file presents two menus: bus options first, PA-RISC specific drivers second.
- Selecting a bus feature influences `drivers/parisc/Makefile` object inclusion.
- Defaults enable historically common PA-RISC support paths, such as `GSC`, `SUPERIO`, chassis drivers, and PDC stable storage.

## Dependencies
- Depends on global kernel Kconfig symbols including `PCI`, `EISA`, `PROC_FS`, `SYSFS`, and `LEDS_CLASS`.
- Build integration is completed by `sources/linux/drivers/parisc/Makefile`.

## Integration Points
- `CONFIG_IOMMU_CCIO` builds `ccio-dma.o`.
- `CONFIG_GSC_LASI` builds `lasi.o asp.o`, so ASP support is tied to LASI configuration.
- `CONFIG_GSC_DINO` builds `dino.o`.
- `CONFIG_CHASSIS_LCD_LED` influences ASP LED registration and builds `led.o`.
- `CONFIG_PDC_STABLE` can be built-in or module because it is tristate.

## Risks
- Incorrect dependencies can expose drivers on machines without required buses or hide support needed for boot-critical legacy hardware.
- Defaults lean toward enabling old platform support; changing them can affect install media and broad PA-RISC hardware coverage.
- `ISA` depends on `EISA`, while `GSC` selects `HAVE_EISA`; configuration interactions matter for systems with WAX/EISA paths.

## Test and Build Signals
- Kconfig testing should verify legal combinations for PCI/GSC/LASI/DINO/CCIO and that disabled parent symbols suppress dependent options.
- Build signals are object inclusion in `drivers/parisc/Makefile` for each symbol.
- Runtime coverage requires PA-RISC hardware or emulation paths with corresponding buses; compile-only matrix coverage is still valuable for dependency correctness.
