# Research: sources/linux/drivers/spi/Kconfig

## Purpose
This file defines the SPI subsystem configuration menu, including the core SPI framework switches, SPI memory/offload support, host controller drivers, protocol drivers, slave handlers, and offload triggers.

## Important APIs/Data Structures
- `menuconfig SPI` gates the whole subsystem and depends on `HAS_IOMEM`.
- `SPI_MASTER`, `SPI_MEM`, and `SPI_OFFLOAD` define core host-side capabilities.
- Listed work-item drivers map to `SPI_AIROHA_SNFI`, `SPI_ALTERA`, `SPI_ALTERA_CORE`, `SPI_ALTERA_DFL`, `SPI_AMLOGIC_SPIFC_A1`, `SPI_AMLOGIC_SPIFC_A4`, `SPI_AMLOGIC_SPISG`, `SPI_ATMEL_QUADSPI`, and `SPI_AMD`.
- `SPI_SLAVE`, `SPI_SLAVE_TIME`, `SPI_SLAVE_SYSTEM_CONTROL`, and `SPI_DYNAMIC` cover target-side and dynamic registration support.

## Control Flow
Kconfig nesting first enables the SPI framework, then enters `if SPI`, then `if SPI_MASTER` for host drivers and protocol masters. Host controller entries are organized mostly alphabetically. After host support, the file defines slave protocol handlers under `if SPI_SLAVE`, dynamic registration, and optional offload trigger choices under `if SPI_OFFLOAD`.

## Dependencies
Dependencies encode architecture, bus, and framework requirements. Examples in this subset include `SPI_AIROHA_SNFI` depending on `ARCH_AIROHA || COMPILE_TEST` and selecting `REGMAP_MMIO`, `SPI_ALTERA_DFL` depending on `FPGA_DFL`, Amlogic drivers depending on `ARCH_MESON || COMPILE_TEST`, `SPI_AMLOGIC_SPISG` depending on `COMMON_CLK`, `SPI_ATMEL_QUADSPI` depending on `ARCH_AT91 || COMPILE_TEST` plus `OF && HAS_IOMEM`, and `SPI_AMD` depending on PCI and `SPI_MEM`.

## Integration Points
Each symbol controls object selection in `drivers/spi/Makefile`. Several entries select helper libraries such as `REGMAP`, `REGMAP_MMIO`, `SPI_ALTERA_CORE`, `SPI_BITBANG`, or `SPI_OFFLOAD`, ensuring dependent code is built with its library code. Help text also documents which drivers expose only `spi-mem` rather than generic SPI messages.

## Risks
Incorrect dependencies can allow compile-test combinations without required headers or subsystems, or hide drivers on valid platforms. The `SPI_AMD` dependency expression is broad because it combines PCI, `SPI_MASTER || X86 || COMPILE_TEST`, and `SPI_MEM`; changes need care to preserve platform and PCI variants. Duplicate or stale help text exists elsewhere in the file, so mechanical edits can accidentally preserve inconsistencies.

## Test/Build Signals
Configuration validation should check that each driver symbol selected in this subset produces the matching object in `Makefile`. `COMPILE_TEST` builds are the main signal for non-native architecture drivers. `make oldconfig`/`menuconfig` should keep the intended nesting, and `make drivers/spi/` with selected symbols should reveal missing dependency selections.
