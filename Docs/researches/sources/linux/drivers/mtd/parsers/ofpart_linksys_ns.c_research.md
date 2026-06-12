# Research: sources/linux/drivers/mtd/parsers/ofpart_linksys_ns.c

## Purpose
`ofpart_linksys_ns.c` provides a Linksys Northstar fixed-partition post-processing quirk. It identifies the active firmware slot using CFE NVRAM and renames firmware-compatible device-tree partitions to `firmware` or `backup`.

## Important APIs/Data Structures
- `ofpart_linksys_ns_bootpartition()` reads and parses the CFE NVRAM `bootpartition` variable.
- `linksys_ns_partitions_post_parse()` mutates parsed `struct mtd_partition` names based on slot order.
- `NVRAM_BOOT_PART` defines the NVRAM key.

## Control Flow
The bootpartition helper attempts to read `bootpartition` into a small buffer and parse it with `kstrtoint()`. It warns on missing or invalid values and defaults to zero. The post-parse function iterates partitions, counts only nodes compatible with `linksys,ns-firmware`, and names the matching ordinal `firmware`; all other firmware-compatible slots are named `backup`.

## Dependencies
The file depends on Broadcom CFE NVRAM access, OF compatibility checks, MTD partition structures, and the fixed-partitions quirk mechanism in `ofpart_core.c`.

## Integration Points
`ofpart_core.c` enables this quirk for the `linksys,ns-partitions` compatible when `CONFIG_MTD_OF_PARTS_LINKSYS_NS` is set. The renamed active `firmware` partition can then be selected consistently by consumers regardless of physical slot.

## Risks
An invalid or missing NVRAM variable silently chooses slot zero after warning. The slot index is based on compatible partition order after fixed partition parsing, so DTS order matters. Multiple non-active slots are all named `backup`, which may be ambiguous if more than two firmware-compatible entries exist.

## Test/Build Signals
Build coverage requires `CONFIG_MTD_OF_PARTS_LINKSYS_NS`. Runtime tests should cover bootpartition values `0` and `1`, invalid NVRAM strings, missing NVRAM, and DTS layouts with exactly two `linksys,ns-firmware` entries.
