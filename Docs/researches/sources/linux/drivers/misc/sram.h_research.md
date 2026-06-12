# Research: sources/linux/drivers/misc/sram.h

## Purpose
`sram.h` defines the private data model shared by the generic SRAM driver and the optional protect-exec helper. It is not a public UAPI header; it coordinates `sram.c` and `sram-exec.c`.

## Important APIs/Data Structures
`struct sram_config` carries platform-specific init and `map_only_reserved` policy. `struct sram_partition` represents a reserved SRAM partition with an I/O base, optional gen_pool, sysfs bin attribute, mutex, and list node. `struct sram_dev` holds the device, main mapping/pool, partition array, and configuration. `struct sram_reserve` is the temporary parsed reserved-region descriptor. The header declares or stubs `sram_check_protect_exec()` and `sram_add_protect_exec()`.

## Control Flow
There is no runtime flow in the header. Compile-time flow depends on `CONFIG_SRAM_EXEC`: real protect-exec helpers are declared when enabled, otherwise inline stubs return `-ENODEV` so `sram.c` can reject `protect-exec` blocks without linking `sram-exec.c`.

## Dependencies
The structures reference kernel types such as `struct device`, `struct gen_pool`, `struct bin_attribute`, `struct mutex`, `struct list_head`, and `struct resource`, which are included by the C files that use this private header.

## Integration Points
`sram.c` fills `struct sram_dev`, allocates `struct sram_partition` entries, and parses `struct sram_reserve` records. `sram-exec.c` consumes `struct sram_partition` and `struct sram_reserve` to validate and track executable SRAM pools.

## Risks
Because this is a private header, changes to structure layout directly affect both C files. The non-`CONFIG_SRAM_EXEC` stubs make `protect-exec` device-tree nodes fail at runtime rather than silently degrading, which is correct but must be expected by board configurations.

## Test/Build Signals
Build signals are successful compilation with and without `CONFIG_SRAM_EXEC`. Runtime behavior should show protect-exec partitions accepted only when the helper is built and rejected with `-ENODEV` otherwise.
