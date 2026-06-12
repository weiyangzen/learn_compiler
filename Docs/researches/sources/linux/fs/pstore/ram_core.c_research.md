# Research: sources/linux/fs/pstore/ram_core.c

## Purpose
`ram_core.c` provides the persistent RAM zone implementation used by `ramoops`. It maps physical memory, manages circular buffers, preserves old contents across boot, and optionally maintains Reed-Solomon ECC data.

## Important APIs/Data Structures
The internal on-memory header is `struct persistent_ram_buffer`, with signature, start, size, and flexible data. Exported helpers include `persistent_ram_new()`, `persistent_ram_free()`, `persistent_ram_write()`, `persistent_ram_write_user()`, `persistent_ram_save_old()`, `persistent_ram_old_size()`, `persistent_ram_old()`, `persistent_ram_free_old()`, `persistent_ram_zap()`, and `persistent_ram_ecc_string()`.

## Control Flow
`persistent_ram_new()` allocates a zone, maps the physical address via `vmap()` for valid PFNs or `ioremap()` for I/O memory, initializes ECC, validates the signature, saves existing content as `old_log`, or zaps invalid/new memory. Writes clamp oversized input to the zone capacity, update size and start atomically under an optional spinlock, copy data with wraparound, and refresh data/header ECC. `persistent_ram_save_old()` copies the current circular buffer into linear `old_log` order after ECC correction checks. Freeing unmaps memory, releases memory regions where needed, frees Reed-Solomon state, old logs, labels, and the zone object.

## Dependencies
The file depends on I/O mapping, vmalloc mapping, page validation, Reed-Solomon library routines, user-copy helpers, atomics, spinlocks, and the zone structure from `ram_internal.h`.

## Integration Points
`ram.c` creates and destroys zones and calls write/read/erase helpers. ECC status strings are appended to pstore records by `ram.c` so users can see corrected or unrecoverable data.

## Risks
ECC sizing reduces usable buffer capacity and is rejected if it consumes the region. Mapping behavior differs between valid RAM PFNs and I/O memory. Circular-buffer wrap and `PRZ_FLAG_NO_LOCK` paths must preserve crash-path safety. Invalid signatures or corrupt header values cause old data to be wiped.

## Test/Build Signals
Runtime signals include successful attachment debug messages, preserved old logs after reboot, correct wraparound behavior for writes larger than the buffer, ECC notices in records, and clean unmap/release behavior on driver removal.
