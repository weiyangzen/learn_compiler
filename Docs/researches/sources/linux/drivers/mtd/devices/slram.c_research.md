# Research: sources/linux/drivers/mtd/devices/slram.c

## Purpose
This driver maps command-line-specified, kernel-unused system RAM ranges as `MTD_RAM` devices. It is intended for manually reserved contiguous memory, typically made unavailable to the kernel with `mem=`.

## Important APIs/Data Structures
- `slram_priv_t` stores the mapped start and end virtual addresses.
- `slram_mtd_list_t` links allocated MTD devices for cleanup.
- Module or built-in parameter `map` supplies triples of name, start, and end/length.
- MTD callbacks: `slram_erase()`, `slram_point()`, `slram_unpoint()`, `slram_read()`, and `slram_write()`.
- `register_device()`, `unregister_devices()`, `handle_unit()`, and `parse_cmdline()` manage mapping and registration.

## Control Flow
Initialization parses either module parameter arrays or the built-in `slram=` command line. Each triple is converted to start and length, where the third argument may be absolute end or `+length`, with `K`/`M` suffix support. Length must align to `SLRAM_BLK_SZ`. Registration allocates list/MTO/private structures, maps the physical range with `memremap()`, fills MTD callbacks, and calls `mtd_device_register()`. Exit unregisters all devices and unmaps the ranges.

## Dependencies
- MTD core and memory remapping APIs.
- Module parameter or `__setup()` boot-parameter parsing.
- Caller/platform discipline to reserve the physical memory away from normal kernel use.

## Integration Points
- Creates MTD devices named by user input and listed through normal MTD interfaces.
- Requires MTD block or char users for practical access.
- Complements `phram.c` but uses older command-line syntax and fixed 16 KiB erase size.

## Risks
- Incorrect ranges can overlap live kernel memory or devices; the driver does not perform strong ownership validation.
- Cleanup on allocation failures in `register_device()` can leave partially linked entries if later allocation or mapping fails.
- `memremap()` uses a mix of WB/WT/WC flags, so actual caching behavior depends on architecture support.
- Bounds checking is delegated to MTD core while callbacks directly copy.

## Test/Build Signals
- Bad parameter count, illegal length, or nonaligned length returns `-EINVAL`.
- Successful registration logs the mapped physical and virtual ranges at debug level.
- Unload should remove every device in `slram_mtdlist`.
