# Research: sources/linux/drivers/spi/spi-cavium.h

## Purpose
Defines the shared data model and MPI register layout for Cavium OCTEON and ThunderX SPI drivers. It lets platform and PCI glue code describe hardware offsets while the common transfer engine accesses registers in a uniform way.

## Important APIs/Data Structures
`OCTEON_SPI_MAX_BYTES` sets the nine-byte per-transaction hardware limit and `OCTEON_SPI_MAX_CLOCK_HZ` caps controller speed. `struct octeon_spi_regs` holds per-platform offsets for config, status, TX, and data registers. `struct octeon_spi` stores the mapped base, cached config, chip-select-enable bits, system frequency, register offsets, and optional clock. The header declares `octeon_spi_transfer_one_message()`. It also defines `union cvmx_mpi_cfg`, `union cvmx_mpi_datx`, `union cvmx_mpi_sts`, and `union cvmx_mpi_tx` bitfields for MPI hardware registers across Cavium variants.

## Control Flow
There is no runtime control flow in the header. It shapes transfer control by exposing register bitfields and accessor macros (`OCTEON_SPI_CFG`, `OCTEON_SPI_STS`, `OCTEON_SPI_TX`, `OCTEON_SPI_DAT0`) used by the common implementation.

## Dependencies
Depends on Linux clock declarations and architecture-provided `CVMX_ADD_IO_SEG` constants when physical OCTEON register addresses are used. Its bitfield layout depends on `__BIG_ENDIAN_BITFIELD` for correct register packing.

## Integration Points
Included by `spi-cavium.c`, `spi-cavium-octeon.c`, and `spi-cavium-thunderx.c`. The glue files initialize `struct octeon_spi_regs`; the common file uses the unions to program transfer mode, chip select, counts, and busy polling.

## Risks
Hardware bitfield definitions are endianness-sensitive, so incorrect build-endian assumptions would corrupt register programming. Multiple Cavium SoC variants expose slightly different reserved and CS fields; the common path mainly uses the generic layout, so variant deviations must stay compatible.

## Test/Build Signals
Compile coverage should include both OCTEON platform and ThunderX PCI users. Runtime signals are correct CPOL/CPHA/CS_HIGH/LSB/3WIRE behavior, valid TX count/total count programming, and busy/status interpretation on big-endian and little-endian builds.
