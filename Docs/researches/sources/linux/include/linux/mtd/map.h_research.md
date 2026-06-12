# Research: sources/linux/include/linux/mtd/map.h

## Purpose
Defines the map-driver abstraction for memory-mapped flash, including bank-width handling, map-word operations, chip-driver registration, VPP/cache hooks, and default MMIO accessors.

## Important APIs/data structures
`map_word` stores one bus-width value across one or more unsigned longs. `struct map_info` describes a mapped flash window, bus width, physical/virtual/cached addresses, optional complex mapping callbacks, cache invalidation, VPP control, and chip-driver private data. `struct mtd_chip_driver` registers probe/destroy callbacks. APIs include `register_mtd_chip_driver()`, `unregister_mtd_chip_driver()`, `do_map_probe()`, and `map_destroy()`. Inline helpers implement map-word load, partial update, all-ones generation, read/write/copy, equality, and bit operations.

Local declaration scan: 73 macros, 11 struct declarations, 0 enum declarations. Notable declarations include structs `device_node`, `module`, `mtd_chip_driver`, `map_info`, `device_node`, `mtd_chip_driver`.

## Control flow
A board or bus driver initializes `map_info`, optionally calls `simple_map_init()`, then calls `do_map_probe()` for a chip driver. Chip drivers use `map_read()`, `map_write()`, `map_copy_from()`, and `map_copy_to()`; these resolve either to inline MMIO helpers or complex-mapping callbacks depending on configuration.

## Dependencies
Includes `linux/bug.h`, `linux/io.h`, `linux/ioport.h`, `linux/string.h`, `linux/types.h`, `linux/unaligned.h`, and `asm/barrier.h`. Compile-time behavior depends heavily on `CONFIG_MTD_MAP_BANK_WIDTH_*` and `CONFIG_MTD_COMPLEX_MAPPINGS`. Direct include scan: `<linux/bug.h>`, `<linux/io.h>`, `<linux/ioport.h>`, `<linux/string.h>`, `<linux/types.h>`, `<linux/unaligned.h>`, `<asm/barrier.h>`.

## Integration points
This is the central bridge between board-specific memory mapping and reusable NOR/ROM/LPDDR chip drivers that eventually expose `struct mtd_info`.

## Risks
Bank-width configuration is compile-time sensitive; unsupported widths trigger `BUG()`. Large bank widths require multi-word comparison and copy handling. Cache invalidation and VPP reference semantics are delegated to map drivers and can break programming if omitted.

## Test/build signals
Build signals include configurations with each enabled bank width and complex/simple mappings. Runtime signals include correct probe, aligned and unaligned reads, writes with memory barriers, cache invalidation after programming, and successful partition registration over mapped flash.
