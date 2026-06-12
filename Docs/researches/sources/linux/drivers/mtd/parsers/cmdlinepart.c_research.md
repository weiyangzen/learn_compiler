# Research: sources/linux/drivers/mtd/parsers/cmdlinepart.c

## Purpose
`cmdlinepart.c` implements the legacy `mtdparts=` command-line and module-parameter parser. It converts text partition specifications into `struct mtd_partition` arrays for matching MTD devices.

## Important APIs/Data Structures
- `struct cmdline_mtd_partition` stores the parsed linked-list entry for one MTD device ID.
- `newpart()` recursively parses comma-separated partition definitions and allocates partition/name storage.
- `mtdpart_setup_real()` parses semicolon-separated MTD device definitions.
- `parse_cmdline_partitions()` resolves the parsed table against `master->name`, computes omitted offsets and fill-up sizes, truncates to device size, and returns a duplicated partition array.
- `SIZE_REMAINING` and `OFFSET_CONTINUOUS` encode `-` size and omitted offset.

## Control Flow
Early boot `__setup("mtdparts=", mtdpart_setup)` stores the raw command-line pointer. Module parameter `mtdparts` can also provide the string before parser registration. On first parse, `mtdpart_setup_real()` splits the string into per-device clauses, uses `newpart()` to validate and build partition definitions, and links each result into the global `partitions` list.

When an MTD device asks for partitions, `parse_cmdline_partitions()` finds a matching `mtd_id`, resolves continuous offsets, expands `-` to the remaining size, truncates oversize partitions, removes zero-sized entries, duplicates the partition array, and returns the count.

## Dependencies
The file depends on the MTD parser registry, `memparse()`, kernel allocation helpers, boot parameter setup, and module parameter infrastructure.

## Integration Points
It registers parser `cmdlinepart`. Mapping drivers and MTD core can request it by name or include it in parser lists. It exports user-visible flags from the text syntax: `ro` maps to `MTD_WRITEABLE`, `lk` to `MTD_POWERUP_LOCK`, and `slc` to `MTD_SLC_ON_MLC_EMULATION`.

## Risks
The parser mutates the command-line buffer while parsing semicolons and parentheses, so it relies on a writable saved command-line string. Partition definitions may overlap or be out of physical order by design, which pushes validation responsibility to users and higher layers. The global parsed state is not reset on module exit, and repeated parsing uses already-mutated partition offsets and sizes.

## Test/Build Signals
Tests should cover multiple MTD IDs, names containing colons, omitted offsets, fill-up partitions, `ro/lk/slc` flags, truncation at flash size, zero-sized removal, and invalid syntax. Build signals include successful module parameter and `__setup` registration with MTD partition parser support.
