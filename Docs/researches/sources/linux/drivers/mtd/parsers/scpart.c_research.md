# Research: sources/linux/drivers/mtd/parsers/scpart.c

## Purpose
`scpart.c` parses Sercomm partition maps stored on flash and matches the discovered partition IDs to device-tree partition definitions.

## Important APIs/Data Structures
- `struct sc_part_desc` contains a Sercomm partition ID, offset, and byte size.
- `scpart_find_partmap()` scans erase blocks for the `SCFLMAPOK` magic.
- `scpart_scan_partmap()` reads descriptor arrays from a map block at offset `0x800`.
- `scpart_parse()` combines the flash map with OF child nodes carrying `sercomm,scpart-id`.

## Control Flow
The parser gets the MTD OF node, locates its `partitions` child, and scans flash from the beginning for up to two mirrored Sercomm map signatures while avoiding bad blocks. When a map is found, descriptors are copied until an all-`0xffffffff` terminator. The parser allocates an output array sized to the number of OF children, then for each child with `sercomm,scpart-id`, finds a matching descriptor, copies offset/size, assigns `of_node`, optional `label`, `read-only`, and `lock` flags, and marks the descriptor as already consumed.

## Dependencies
The file depends on MTD read and bad-block APIs, OF property access, MTD parser registration, and kernel allocation helpers.

## Integration Points
It registers parser `scpart` for compatible `sercomm,sc-partitions` and provides `MODULE_ALIAS("scpart")`. Device tree supplies stable names and policy flags, while flash supplies the mutable offset/size table.

## Risks
The descriptor format is assumed CPU-native endian, so cross-endian images are not handled. The flash scan stops on the first bad block encountered in the leading scan range, which can hide later mirrors. `of_node_put(pp)` after `for_each_child_of_node()` is only meaningful on early loop exits; care is needed if this pattern changes. If no OF child matches a flash ID, the parser returns no partitions despite a valid flash map.

## Test/Build Signals
Tests should cover valid first and mirrored maps, bad read length, no partitions node, ID mismatch, duplicate IDs, read-only and lock flags, bad-block scan behavior, and native-endian descriptor interpretation. Build signals include OF match registration and alias.
