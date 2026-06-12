# Research: sources/linux/drivers/mtd/parsers/ofpart_core.c

## Purpose
`ofpart_core.c` parses MTD partition layouts described in device tree. It supports the modern `fixed-partitions` binding, optional vendor post-parse quirks, and the obsolete flat `partitions` property binding.

## Important APIs/Data Structures
- `struct fixed_partitions_quirks` carries an optional `post_parse()` callback.
- `parse_fixed_partitions()` implements the modern OF parser.
- `parse_ofoldpart_partitions()` implements the obsolete `partitions` and `partition-names` property parser.
- `parse_ofpart_match_table` matches `fixed-partitions` and optional vendor compatibles.
- `ofpart_parser` and `ofoldpart_parser` are registered at module init.

## Control Flow
The modern parser gets the MTD device node, prefers a dedicated `partitions` child for master devices, and falls back to direct child nodes when no dedicated node exists. It verifies the dedicated node matches a known partition compatible, counts partition child nodes, allocates `struct mtd_partition` entries, and reads each child's `reg`, `label` or `name`, `read-only`, `lock`, and `slc-mode` properties.

For fallback direct-child parsing, children with their own `compatible` are skipped and a legacy workaround treats `#size-cells = <0>` as one cell. After parsing, the vendor quirk hook can rename or adjust entries. The old parser reads an array of fixed 32-bit offset/length pairs, uses bit 0 of length for read-only, and optionally assigns strings from `partition-names`.

## Dependencies
The file depends on OF APIs, MTD partition structures, parser registration, and optional quirk headers for BCM4908 and Linksys NS. It is controlled by Kconfig symbols for those optional quirks.

## Integration Points
Parser `fixed-partitions` integrates with device-tree partition nodes and can invoke `bcm4908_partitions_post_parse()` or `linksys_ns_partitions_post_parse()`. Parser `ofoldpart` preserves compatibility with older device trees. Module aliases allow MTD core to autoload this module by parser name.

## Risks
Fallback direct-child parsing exists for compatibility and can accidentally treat non-partition child nodes as partitions unless they carry a compatible property. Malformed `reg` properties abort dedicated parsing entirely. The parser stores OF node and string pointers directly, so lifetime depends on OF node references and static device-tree storage. Vendor post-parse hooks can override labels, which may surprise consumers expecting literal DTS names.

## Test/Build Signals
Tests should cover dedicated `fixed-partitions`, direct-child fallback, obsolete property parsing, malformed `reg`, read-only/lock/slc flags, `#size-cells = <0>` fallback, and both optional quirk configurations. Build signals include module aliases `fixed-partitions` and `ofoldpart`.
