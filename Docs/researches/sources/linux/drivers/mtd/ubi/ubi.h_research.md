# Research: sources/linux/drivers/mtd/ubi/ubi.h

## Purpose

`ubi.h` is the main private header for the UBI implementation. It declares core constants, shared in-memory structures, subsystem interfaces, helper macros, inline wrappers, and optional feature stubs used across attach, EBA, I/O, volume management, wear leveling, fastmap, block, and kernel API code.

## Important APIs And Data Structures

- Core constants define device limits, I/O retry count, protection queue length, unmapped LEB marker, debugfs naming, and reserved PEB counts.
- Error enums define UBI I/O classifications, EBA move outcomes, and fastmap attach outcomes.
- `struct ubi_device` is the central state object: volume table, volume array, accounting counters, EBA locking, fastmap state, WL trees/queues/workers, MTD geometry, shared buffers, and debug state.
- `struct ubi_volume` stores live per-volume metadata, open counters, update state, EBA table pointer, flags, and optional fastmap checkmap.
- `struct ubi_volume_desc`, `struct ubi_wl_entry`, `struct ubi_ainf_peb`, `struct ubi_ainf_volume`, `struct ubi_attach_info`, and `struct ubi_work` are shared across subsystems.
- Function prototypes expose internal subsystem boundaries for attach, vtbl, vmt, upd, misc, eba, wl, io, build, kapi, scan, fastmap, and block layers.
- Inline helpers manage VID buffers, data-area I/O offset translation, read-only mode transition, volume index/ID conversion, fastmap volume detection, and RB-tree/protection-queue iteration.

## Control Flow

This header does not own a runtime algorithm, but it codifies the call graph. Higher-level KAPI and character-device operations call volume/update/EBA APIs. EBA calls WL and I/O APIs. WL calls I/O and EBA copy APIs. Attach and volume-table code populate `struct ubi_device` and `struct ubi_volume` before the device becomes visible.

Inline wrappers add important behavior: `ubi_io_write_data()` can emulate a power cut and switch the device read-only before delegating to `ubi_io_write()`, while `ubi_ro_mode()` centralizes the transition to read-only mode with logging and stack dumping. VID buffer helpers hide unaligned VID header placement from callers.

## Dependencies

`ubi.h` depends on Linux kernel core types, lists, RB trees, locks, wait queues, cdev/device infrastructure, slabs, vmalloc, notifiers, MTD interfaces, public `<linux/mtd/ubi.h>`, page-table helpers, `ubi-media.h`, and `debug.h`.

## Integration Points

Every listed implementation file includes this header. It is the integration contract between `io.c`, `wl.c`, `vmt.c`, `vtbl.c`, `upd.c`, `misc.c`, `nvmem.c`, KAPI, attach, fastmap, and block support. The externally visible public ABI remains in `<linux/mtd/ubi.h>`, while this header is the private internal ABI.

## Risks

`struct ubi_device` and `struct ubi_volume` contain many fields protected by different locks; misuse can cause races between volume operations, EBA remapping, WL movement, and device teardown. Inline stubs for optional fastmap/block features must preserve semantics when configs are disabled. Volume ID conversion for internal volumes depends on `ubi->vtbl_slots`. The `ubi_vid_io_buf` pointer-shift pattern is easy to misuse if callers allocate only `struct ubi_vid_hdr` where an aligned buffer is required.

## Test/Build Signals

Build signals include all UBI translation units compiling under combinations of `CONFIG_MTD_UBI_FASTMAP` and `CONFIG_MTD_UBI_BLOCK`. Runtime signals include correct attach/detach, volume lifecycle, read-only transitions, fastmap-disabled stubs behaving as no-ops, and no lockdep/refcount issues across open, update, resize, and wear-leveling operations.
