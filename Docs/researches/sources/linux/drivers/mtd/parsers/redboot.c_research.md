# Research: sources/linux/drivers/mtd/parsers/redboot.c

## Purpose
`redboot.c` parses RedBoot Flash Image System (FIS) directory tables and exposes the listed images as Linux MTD partitions.

## Important APIs/Data Structures
- `struct fis_image_desc` mirrors RedBoot FIS directory entries.
- `struct fis_list` is a temporary sorted linked list of valid descriptors.
- Module parameter `directory` selects the erase block containing the FIS directory; negative values count backward from the end.
- `parse_redboot_of()` can override `directory` from the `fis-index-block` device-tree property.
- `parse_redboot_partitions()` is the parser callback.

## Control Flow
The parser resolves the directory block from module parameter or device tree, skips bad blocks in the chosen direction, reads one erase block, and searches for the `FIS directory` entry. If that entry indicates swapped endianness, it byte-swaps descriptor numeric fields and adjusts the slot count. It then walks descriptors until the deleted/end marker, adjusts flash bases by parser origin or device size mask, inserts entries sorted by flash offset, optionally adds `unallocated` gaps, and builds the final partition array with copied names.

## Dependencies
The file depends on MTD read and bad-block APIs, OF property reads, vmalloc, module parameters, and optional Kconfig switches `CONFIG_MTD_REDBOOT_PARTS_UNALLOCATED` and `CONFIG_MTD_REDBOOT_PARTS_READONLY`.

## Integration Points
It registers parser `RedBoot` for compatible `redboot-fis` and provides `MODULE_ALIAS("RedBoot")` for parser-name autoloading. `data->origin` allows parent map drivers to provide a base address adjustment.

## Risks
The checksum helper currently accepts all descriptors, so corrupt entries may become partitions if their markers look plausible. Negative directory scanning can fail on devices with bad blocks near the end. Endianness and slot-count inference depends on the FIS directory self-entry. Optional unallocated partition creation assumes a gap of at least one erase block plus image size.

## Test/Build Signals
Tests should include positive and negative directory indices, DT `fis-index-block`, bad block skipping, swapped and native-endian tables, deleted entries, read-only RedBoot partitions, and optional unallocated gaps. Build signals include module parameter registration and parser alias.
