# Research: sources/linux/drivers/mtd/maps/map_funcs.c

## Purpose
`map_funcs.c` provides out-of-line simple map I/O operations when complex mappings are enabled, allowing `simple_map_init()` to fill function pointers instead of relying only on inline helpers.

## Important APIs/Data Structures
The exported API is `simple_map_init(struct map_info *map)`. Static functions wrap `inline_map_read()`, `inline_map_write()`, `inline_map_copy_from()`, and `inline_map_copy_to()`. `map_word` and `struct map_info` are the key MTD map-layer data types.

## Control Flow
Callers fill basic map fields such as `virt`, `phys`, `size`, and `bankwidth`, then call `simple_map_init()`. The function validates bank width with `BUG_ON(!map_bankwidth_supported())` and assigns read, write, copy-from, and copy-to callbacks.

## Dependencies
The file depends on MTD map helpers and XIP annotations. It is built only when `CONFIG_MTD_COMPLEX_MAPPINGS` and `CONFIG_MTD` select it through the maps Makefile.

## Integration Points
Most map drivers in this subset call `simple_map_init()` to connect a linear MMIO window to chip probes such as CFI, JEDEC, ROM, RAM, or QINFO.

## Risks
Unsupported bank widths trigger `BUG_ON()`, so callers must validate board data before initializing. The functions assume the basic `map_info` fields are correct and do not perform range checks.

## Test/Build Signals
Build signal is successful export of `simple_map_init`. Runtime failures are usually immediate kernel BUGs on unsupported bank widths or downstream probe failures caused by bad map fields.
