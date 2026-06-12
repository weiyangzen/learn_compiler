# Research: sources/linux/drivers/i2c/busses/Kconfig

## Purpose
This Kconfig file declares the hardware I2C and SMBus adapter drivers. It groups PC SMBus host controllers, ACPI and Mac drivers, embedded/system-on-chip controllers, external adapters, and miscellaneous bus drivers.

## Important APIs/Data Structures
Important symbols in this work item include `I2C_ALI1535`, `I2C_ALI1563`, `I2C_ALI15X3`, `I2C_AMD756`, `I2C_AMD8111`, `I2C_AMD_MP2`, `I2C_AMD_ASF`, `I2C_ALTERA`, `I2C_ASPEED`, and `I2C_ACORN`. The file also declares many other hardware adapters consumed by the busses Makefile.

## Control Flow
The entire menu depends on `HAS_IOMEM`. Subsections add further architecture or bus dependencies. PC SMBus entries depend mostly on `PCI` and often `HAS_IOPORT`; embedded entries tend to depend on architecture symbols, `OF`, or `COMPILE_TEST`; ACPI-specific entries sit under ACPI-related conditions.

## Dependencies
The listed drivers show several dependency styles: ALi and AMD legacy SMBus drivers require PCI I/O port access; AMD MP2 requires PCI and ACPI; AMD ASF depends on `I2C_PIIX4` and selects `I2C_SLAVE`; Altera requires OF and supported SoC or compile testing; Aspeed depends on `ARCH_ASPEED` or compile testing.

## Integration Points
`sources/linux/drivers/i2c/busses/Makefile` maps these symbols to object files. Top-level `sources/linux/drivers/i2c/Kconfig` sources this file under `if I2C`, so every symbol here also depends on the I2C subsystem being enabled.

## Risks
Dependency mistakes can expose drivers on unsupported systems or hide them from compile-test coverage. Selecting helpers such as `I2C_SLAVE` changes subsystem-wide capabilities. Because the file is large and grouped by hardware class, misplaced entries can be built under the wrong menu assumptions.

## Test/Build Signals
For this work item, build signals include object selection for each named driver in `busses/Makefile`, menu visibility under required architecture/PCI/ACPI/OF combinations, and compile-test coverage for SoC drivers where `COMPILE_TEST` is supported.
