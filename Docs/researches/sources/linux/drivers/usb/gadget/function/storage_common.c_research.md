# Research: sources/linux/drivers/usb/gadget/function/storage_common.c

## Purpose
`storage_common.c` provides shared descriptors and LUN helper functions for USB mass-storage gadget implementations. It exports FS/HS/SS bulk endpoint descriptor arrays, backing-file open/close/sync logic, CD-ROM address formatting, and configfs/sysfs-style show/store helpers for LUN attributes.

## Important APIs/data structures
The file exports `fsg_intf_desc`, full-speed/high-speed/SuperSpeed bulk endpoint descriptors, SuperSpeed endpoint companion descriptors, and speed-specific descriptor arrays. LUN APIs include `fsg_lun_open()`, `fsg_lun_close()`, `fsg_lun_fsync_sub()`, `store_cdrom_address()`, and `fsg_show_*`/`fsg_store_*` helpers for read-only, no-FUA, file, CD-ROM, removable, inquiry string, and forced eject attributes.

## Control flow
Mass-storage functions reuse the exported descriptors during bind and patch subclass/protocol/interface/endpoint details as needed. `fsg_lun_open()` attempts read-write open unless the LUN starts read-only, falls back to read-only for access errors, validates regular/block files, derives block size and sector count, enforces CD-ROM minimum/maximum sector constraints, closes any previous medium, and updates LUN metadata. Store helpers parse user input, acquire the caller-provided `filesem` when needed, and update LUN state or media while setting unit-attention data for medium transitions.

## Dependencies
The implementation depends on kernel file/block APIs, inode inspection, `vfs_fsync()`, kstrtox helpers, unaligned big-endian stores, USB composite descriptors, and definitions from `storage_common.h`.

## Integration points
It is shared by mass-storage style functions that own `struct fsg_lun` instances and a `filesem`. It exports symbols GPL-only so function drivers can build as separate objects/modules while sharing descriptor templates and LUN attribute behavior.

## Risks
`fsg_store_file()` mutates the input buffer to strip a trailing newline despite receiving `const char *`, which is a known sharp edge for callers. Correct locking depends on callers passing and respecting the same `filesem`. Backing-file validation must handle block devices, permissions, and read-only fallback correctly. Forced eject clears medium-removal prevention, so caller policy must expose it carefully.

## Test/build signals
Build signals are successful linking of mass-storage gadget users against the exported symbols. Runtime signals include descriptor enumeration at FS/HS/SS, successful binding of regular files and block devices, correct read-only fallback, CD-ROM sector validation, unit-attention changes on insert/eject, and `nofua` toggling causing fsync when returning to synchronous mode.
