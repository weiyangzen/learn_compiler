# Research: sources/linux/drivers/mtd/ubi/Kconfig

## Purpose
This Kconfig file defines configuration options for UBI support over MTD devices, including core UBI, wear-leveling policy, bad-block reservation, Fastmap, gluebi, ubiblock, fault injection, and NVMEM exposure.

## Important APIs/data structures
Key symbols are `MTD_UBI`, `MTD_UBI_WL_THRESHOLD`, `MTD_UBI_BEB_LIMIT`, `MTD_UBI_FASTMAP`, `MTD_UBI_GLUEBI`, `MTD_UBI_BLOCK`, `MTD_UBI_FAULT_INJECTION`, and `MTD_UBI_NVMEM`. Defaults, ranges, dependencies, and help text describe runtime policy and build inclusion.

## Control flow
Selecting `MTD_UBI` enables the nested options. Integer options set compile-time defaults used by UBI wear leveling and bad block handling. Boolean/tristate options include or exclude optional code paths such as Fastmap or block-device support.

## Dependencies
`MTD_UBI` selects `CRC32`. `MTD_UBI_BLOCK` depends on `BLOCK`, fault injection depends on debugfs fault injection, and NVMEM support depends on `NVMEM`.

## Integration points
The UBI Makefile consumes these symbols to include objects. Runtime behavior in UBI attach, wear-leveling, fastmap, gluebi, block, and nvmem code is shaped by these configuration choices.

## Risks
Misconfigured bad-block reserve limits can under-reserve NAND capacity or waste space. Fastmap is marked experimental in the help text and changes attach behavior. Enabling gluebi or ubiblock exposes additional device interfaces that need matching userspace expectations.

## Test/build signals
Expected build products change with symbol values: `ubi.o` for core, `fastmap.o` for Fastmap, `block.o` for UBI block, plus optional `gluebi.o` and `nvmem.o`. Kconfig range checks prevent invalid integer values.
