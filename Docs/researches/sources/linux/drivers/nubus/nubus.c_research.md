# Research: sources/linux/drivers/nubus/nubus.c

## Purpose
This file implements Macintosh NuBus slot scanning and ROM resource parsing. It discovers boards in NuBus slots, parses board and functional resource directories, exports resource-reading helpers, populates a global functional resource list, and registers discovered boards as NuBus devices.

## Important APIs/data structures
The global `LIST_HEAD(nubus_func_rsrcs)` holds parsed functional resources. `nubus_parent` is the parent device for slot devices. Public helper APIs include `nubus_dirptr()`, `nubus_get_rsrc_mem()`, `nubus_get_rsrc_str()`, `nubus_seq_write_rsrc_mem()`, directory open/read/rewind helpers, `nubus_first_rsrc_or_null()`, `nubus_next_rsrc_or_null()`, and `nubus_find_rsrc()`.

Internal parsing uses `struct nubus_board`, `struct nubus_rsrc`, `struct nubus_dir`, and `struct nubus_dirent`. The `populate_procfs` module parameter controls expensive per-resource procfs population.

## Control flow
`subsys_initcall(nubus_init)` runs only on Macintosh systems. It initializes NuBus procfs, registers the parent device, and scans slots 9 through 14. For each slot, `nubus_probe_slot()` searches for a valid format-block bytelane pattern near the top of slot ROM space. `nubus_add_board()` parses the format block, validates the directory offset and test pattern, locates the root directory, parses the board resource, then parses functional resources in ascending resource-ID order and appends valid entries to `nubus_func_rsrcs`. It finally registers the board with the NuBus bus layer.

Resource parsing handles board names, icons, vendor info, driver directories, display resources, network MAC addresses, CPU memory/ROM info, and generic unknown resource files.

## Dependencies
The file depends on m68k Macintosh platform checks (`MACH_IS_MAC`), NuBus address macros and structures, hardware register presence testing, proc helper functions from `proc.c`, device registration from `bus.c`, seq_file, slab allocation, and ROM byte-lane semantics.

## Integration points
Other NuBus drivers use exported resource helpers and iterate `nubus_func_rsrcs`. The bus layer registers the parsed board devices. The proc layer receives board and resource callbacks to expose optional procfs entries.

## Risks
The parser walks raw ROM address space with byte-lane masks and can detect movement outside slot space only after pointer arithmetic. Some historical ROMs have malformed length, CRC, or resource data, so the code favors tolerant warnings. Resource IDs must be strictly ascending to avoid duplicates. Procfs population is disabled by default because some ROM traversal is expensive.

## Test/build signals
Build includes `nubus.o` through the NuBus Makefile. Runtime signs on supported Macintosh hardware include `NuBus: Scanning NuBus slots.` logs, `slot.X` devices, resource debug logs when enabled, populated `nubus_func_rsrcs`, and optional `/proc/bus/nubus` resource trees when `nubus.populate_procfs=1`.
