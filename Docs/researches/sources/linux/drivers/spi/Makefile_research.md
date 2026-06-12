# Research: sources/linux/drivers/spi/Makefile

## Purpose
This file maps SPI Kconfig symbols to the objects built for the SPI core, SPI memory support, offload support, host controller drivers, protocol drivers, slave handlers, and offload triggers.

## Important APIs/Data Structures
- Core objects include `spi.o`, `spi-mem.o`, `spi-mux.o`, `spi-offload.o`, `spidev.o`, and `spi-loopback-test.o`.
- Work-item mappings include `spi-airoha-snfi.o`, `spi-altera-platform.o`, `spi-altera-core.o`, `spi-altera-dfl.o`, `atmel-quadspi.o`, `spi-amd.o`, `spi-amd-pci.o`, and the Amlogic SPIFC/SPISG objects.
- Composite objects include examples such as `spi-dw-y`, `spi-octeon-objs`, `spi-pxa2xx-core-y`, and `spi-thunderx-objs`.

## Control Flow
Kbuild evaluates `obj-$(CONFIG_...)` assignments based on resolved configuration symbols. Most host controller object assignments are alphabetical, with protocol and slave handlers placed later. `CONFIG_SPI_AMD` builds both the shared AMD SPI controller implementation and its PCI wrapper.

## Dependencies
This file depends on Kconfig to prevent invalid object combinations. Shared-core arrangements, such as Altera and AMD, require Kconfig to select or enable the common object alongside wrapper drivers. The build system interprets `-y`, `-m`, and composite object variables.

## Integration Points
The Makefile is the build integration surface for every SPI source file in this subset except the SoundWire file. It ties `SPI_ALTERA_CORE` to code exported from `spi-altera-core.c`, `SPI_ALTERA` to the platform wrapper, `SPI_ALTERA_DFL` to the DFL wrapper, and `SPI_AMD` to both platform and PCI AMD pieces.

## Risks
Adding a Kconfig entry without a matching object line, or vice versa, creates dead configuration or unbuildable code. Multi-object symbols can accidentally force platform-specific code into builds where its dependencies are not selected. Alphabetical conventions reduce merge conflicts but are not enforced by Kbuild.

## Test/Build Signals
The direct signal is whether `make drivers/spi/` compiles the expected objects for a selected `.config`. For this subset, enabling `SPI_AMD` should attempt both `spi-amd.o` and `spi-amd-pci.o`, while enabling `SPI_ALTERA_DFL` should include the DFL wrapper and selected Altera core.
