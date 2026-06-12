# Research: sources/linux/drivers/misc/sram.c

## Purpose
`sram.c` is the generic on-chip SRAM platform driver. It maps SRAM resources, creates genalloc pools for unreserved and requested reserved regions, optionally exports reserved regions through sysfs binary files, and handles special platform initialization for Atmel secure RAM and NVIDIA Tegra SYSRAM.

## Important APIs/Data Structures
The driver uses `struct sram_dev`, `struct sram_partition`, `struct sram_reserve`, and `struct sram_config` from `sram.h`. Important helpers are `sram_add_pool()`, `sram_add_export()`, `sram_add_partition()`, `sram_reserve_regions()`, and `sram_free_partitions()`. The platform driver matches `mmio-sram`, `atmel,sama5d2-securam`, and Tegra SYSRAM compatibles.

## Control Flow
Probe allocates `struct sram_dev`, maps the whole SRAM unless `map_only_reserved` is set, creates the main gen_pool when applicable, enables an optional clock, parses child reserved regions from device tree, and calls any platform-specific init hook. Reserved blocks are validated against the parent resource, sorted, converted into partitions when marked `export`, `pool`, or `protect-exec`, and gaps are added to the main pool. Remove frees sysfs exports and warns if pools still have outstanding allocations.

## Dependencies
The file depends on platform resources, device tree address parsing, genalloc, ioremap/ioremap_wc, list sorting, optional clocks, regmap/syscon for Atmel secure RAM readiness, and the protect-exec helpers declared in `sram.h`.

## Integration Points
Device-tree child nodes drive partition behavior through `export`, `pool`, `protect-exec`, and optional `label` properties. Exported partitions become binary sysfs files named from the physical start address. Pool partitions become named gen_pools for other drivers. Protect-exec partitions integrate with `sram-exec.c`. Atmel secure RAM waits on the secure module regmap before use, while Tegra SYSRAM maps only explicitly reserved ranges.

## Risks
Sysfs binary read/write directly copies to/from I/O memory and relies on the sysfs core respecting `battr.size`. Overlapping child regions are caught after sorting, but the diagnostic text says "starts after current offset" while testing for `block->start < cur_start`. A block marked both `pool` and `protect-exec` would call `sram_add_pool()` twice for the same partition path. Remove only warns on outstanding allocations; it cannot force cleanup.

## Test/Build Signals
Build needs OF, platform, genalloc, and relevant SoC dependencies. Runtime tests should cover no-child SRAM pool creation, reserved block sorting and overlap rejection, exported bin_file read/write, named pool registration, protect-exec page-alignment handling, Tegra map-only-reserved behavior, Atmel readiness polling, and remove-time allocation warnings.
