# Research: sources/linux/drivers/mtd/devices/phram.c

## Purpose
This driver maps explicitly provided physical memory ranges as RAM MTD devices. It supports module parameters, built-in boot parameters with deferred parsing, and OF platform devices compatible with `"phram"`.

## Important APIs/Data Structures
- `struct phram_mtd_list` embeds `mtd_info`, a list node, and a cached/uncached mapping flag.
- MTD callbacks: `phram_erase()`, `phram_point()`, `phram_unpoint()`, `phram_read()`, and `phram_write()`.
- Mapping helpers: `phram_map()` and `phram_unmap()`.
- Registration helpers: `register_device()` and `unregister_devices()`.
- Parameter parsing helpers: `parse_num64()`, `parse_name()`, `kill_final_newline()`, and `phram_setup()`.

## Control Flow
`init_phram()` first checks kernel lockdown for `LOCKDOWN_DEV_MEM`, then registers a platform driver and, for built-in use, parses any deferred `phram.phram=` parameter. Parameter parsing splits `<name>,<start>,<length>[,<erasesize>]`, supports `ki`/`Mi`/`Gi` suffixes, validates nonzero erase geometry and divisibility, then registers a device. OF probe obtains the memory resource and registers it with page-sized erases; the presence of `no-map` chooses uncached `ioremap()` instead of cached `memremap()`. Removal unregisters and unmaps.

## Dependencies
- MTD core, platform driver and OF address APIs.
- `memremap()`/`memunmap()` for cached mappings and `ioremap()`/`iounmap()` for uncached mappings.
- Linux security lockdown framework.

## Integration Points
- Module parameter `phram=...` and built-in `phram.phram=...` configure ad hoc devices.
- OF nodes with compatible `"phram"` can describe physical RAM ranges and provide MTD labels.
- Registered devices are `MTD_RAM` with direct access callbacks.

## Risks
- The driver intentionally exposes arbitrary physical memory as writable MTD, so lockdown gating is critical.
- Parameter parsing mutates the numeric token when stripping unit suffixes.
- OF `register_device()` passes `NULL` name and relies on `mtd_set_of_node()` label handling.
- Bounds checking is delegated to MTD core, while callbacks directly copy into mapped memory.

## Test/Build Signals
- Lockdown can cause init to fail before any device is registered.
- Bad parameter format reports parse errors and returns an error.
- Runtime success is visible through MTD registration and the info log showing mapped length/start/erasesize.
