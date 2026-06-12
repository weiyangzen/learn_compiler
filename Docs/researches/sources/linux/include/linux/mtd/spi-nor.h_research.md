# Research: sources/linux/include/linux/mtd/spi-nor.h

## Purpose
Defines the SPI NOR command opcodes, status/configuration bits, protocol encodings, hardware capability masks, controller ops, and `struct spi_nor` device contract.

## Important APIs/data structures
Opcode macros cover read, fast/dual/quad/octal read, page program, erase, ID/SFDP, reset, 4-byte addressing, bank registers, EVCR, and security registers. Status bits cover WIP/WEL, block protect, quad-enable variants, and program/erase errors. `enum spi_nor_protocol` encodes instruction/address/data bus widths and DTR mode, with inline helpers to extract fields. `struct spi_nor_hwcaps` reports controller capabilities. `struct spi_nor_controller_ops` defines read/write/reg/dirmap hooks. `struct spi_nor` stores MTD, lock, spi-mem device, controller ops, flash parameters, commands, protocols, address width, bounce buffer, write-protection state, and private data. `spi_nor_scan()` initializes the device.

Local declaration scan: 130 macros, 18 struct declarations, 6 enum declarations. Notable declarations include structs `spi_nor_hwcaps`, `spi_nor`, `spi_nor_controller_ops`, `flash_info`, `spi_nor_manufacturer`, `spi_nor_flash_parameter`; enums `spi_nor_protocol`, `spi_nor_cmd_ext`, `spi_nor_protocol`, `spi_nor_protocol`, `spi_nor_protocol`, `spi_nor_cmd_ext`.

## Control flow
A SPI NOR controller creates `struct spi_nor`, advertises capabilities, calls `spi_nor_scan()`, then MTD operations issue register or memory operations using selected protocols/opcodes and controller hooks. Protocol helpers pack/unpack bus widths at compile time.

## Dependencies
Includes bitops, mutex, MTD core, and SPI memory APIs through this header's include set; it depends on SPI NOR core implementation files for scanning and operation execution. Direct include scan: `<linux/bitops.h>`, `<linux/mtd/mtd.h>`, `<linux/spi/spi-mem.h>`.

## Integration points
Primary public interface between SPI NOR controller drivers, the SPI memory layer, and MTD core.

## Risks
Opcode/protocol combinations must match both flash and controller capabilities. Quad/octal enable bits are vendor-specific. 4-byte addressing and DTR command extension state can corrupt accesses if selected incorrectly.

## Test/build signals
Build signals include SPI NOR core and controller drivers. Runtime signals include SFDP/JEDEC ID detection, protocol selection within hwcaps, erase/program/read tests, lock/protection handling, and dirmap operation correctness.
