# Research: sources/linux/include/linux/mtd/nand.h

## Purpose
Defines the generic NAND core abstraction shared by raw NAND, SPI-NAND, and other NAND-like layers above MTD.

## Important APIs/data structures
`struct nand_device` embeds `struct mtd_info` and carries memory organization, ECC configuration, row conversion, bad-block table state, and low-level NAND ops. Important supporting types include `nand_memory_organization`, `nand_pos`, `nand_page_io_req`, ECC property/engine/context structures, `nand_io_iter`, and BBT status enums. APIs cover ECC engine discovery/init/cleanup, request tweaking, OOB layouts, device init/cleanup/register/unregister, position/offset/row conversion, page/block iterators, bad-block table operations, and MTD erase/max-bad-block adapters.

Local declaration scan: 6 macros, 58 struct declarations, 14 enum declarations. Notable declarations include structs `nand_device`, `nand_memory_organization`, `nand_row_converter`, `nand_pos`, `nand_page_io_req`, `nand_pos`; enums `nand_page_io_req_type`, `nand_page_io_req_type`, `nand_ecc_engine_type`, `nand_ecc_placement`, `nand_ecc_algo`, `nand_ecc_engine_type`.

## Control flow
Specialized NAND drivers detect geometry and ECC requirements, call `nanddev_init()`, then use MTD wrappers and NAND iterators to translate byte/OOB requests into page or block requests. ECC prepare/finish hooks wrap page I/O and BBT helpers track block health.

## Dependencies
Includes `linux/mtd/mtd.h` and depends on MTD OOB, errno, bitops, and module infrastructure available through kernel headers. Optional software ECC engine getters depend on their Kconfig options. Direct include scan: `<linux/mtd/mtd.h>`.

## Integration points
Forms the common layer between MTD core and raw NAND/SPI-NAND implementations, allowing shared ECC, OOB layout, bad-block, geometry, and iterator logic.

## Risks
Memory-organization fields must be initialized before helper arithmetic. The offset-to-position helpers use division and target/LUN/plane assumptions that must match device geometry. ECC request tweaking may bounce buffers, so drivers must honor restored requests and buffer lifetimes.

## Test/build signals
Build signals include NAND core plus raw NAND/SPI-NAND configurations. Runtime signals include successful NAND registration, correct offset/position conversion, ECC strength validation, BBT initialization/update, and MTD I/O across page and eraseblock boundaries.
