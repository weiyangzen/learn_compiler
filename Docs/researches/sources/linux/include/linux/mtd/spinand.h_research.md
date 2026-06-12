# Research: sources/linux/include/linux/mtd/spinand.h

## Purpose
Defines SPI-NAND operation templates, feature/status bits, manufacturer/device description tables, on-die ECC/OTP metadata, bus-interface handling, `struct spinand_device`, and SPI-NAND helper APIs.

## Important APIs/data structures
SPI memory operation macros describe reset, write-enable/disable, read-ID, get/set feature, block erase, page read, cache read variants from 1S through 8D, program load/execute, and octal DTR operations. Register bits cover block lock, config, ECC enable, quad enable, busy, erase/program failure, and ECC status. Structures include `spinand_id`, `spinand_devid`, manufacturer ops/table entries, `spinand_op_variants`, `spinand_ecc_info`, OTP ops/layouts, `spinand_info`, `spinand_mem_ops`, dirmap descriptors, and `spinand_device`. APIs match/init chips, update config/registers, write-enable, select target, wait, read/write pages, size/read/write OTP, and set MTD OTP ops.

Local declaration scan: 89 macros, 53 struct declarations, 6 enum declarations. Notable declarations include structs `spinand_op`, `spinand_device`, `spinand_id`, `spinand_devid`, `spinand_manufacturer_ops`, `spinand_manufacturer`; enums `spinand_readid_method`, `spinand_bus_interface`, `spinand_bus_interface`, `spinand_bus_interface`, `spinand_bus_interface`, `spinand_readid_method`.

## Control flow
The SPI-NAND core matches read-ID data against manufacturer tables, selects supported op variants based on SPI memory controller capability, configures ECC/quad/octal state, performs page-cache read/program sequences, polls status, and exposes the embedded generic NAND device through MTD.

## Dependencies
Includes mutex, bitops, device, MTD core, generic NAND core, SPI, and SPI memory headers. Direct include scan: `<linux/mutex.h>`, `<linux/bitops.h>`, `<linux/device.h>`, `<linux/mtd/mtd.h>`, `<linux/mtd/nand.h>`, `<linux/spi/spi.h>`, `<linux/spi/spi-mem.h>`.

## Integration points
Bridges SPI memory controllers and manufacturer chip tables to the generic NAND and MTD layers, including on-die ECC and OTP support.

## Risks
Operation variants must match controller bus capabilities and chip requirements. Status ECC interpretation is manufacturer-specific. Multi-die target selection, continuous read, OTP layout, and octal DTR configuration need per-chip care.

## Test/build signals
Build signals include SPI-NAND core and manufacturer tables. Runtime signals include ID matching, selected op variants, config register updates, page read/write/erase with ECC stats, OTP access, and target selection on multi-die devices.
