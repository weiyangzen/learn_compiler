# Research: sources/linux/drivers/mtd/ubi/io.c

## Purpose

`io.c` implements the low-level UBI I/O layer over MTD physical eraseblocks (PEBs). It normalizes raw `mtd_read`, `mtd_write`, `mtd_erase`, bad-block handling, EC-header access, VID-header access, NOR erase preparation, and optional debug self-checks. The file is intentionally defensive: every on-flash EC or VID header read from media is checked for magic, CRC, version, offsets, type fields, and consistency with the current `struct ubi_device`.

## Important APIs And Data Structures

- `ubi_io_read()` and `ubi_io_write()` are the generic PEB byte-range operations. They enforce PEB bounds, offsets, alignment for writes, bad-block checks, read retries, debug fault injection, and optional post-write verification.
- `ubi_io_sync_erase()` erases one PEB synchronously and optionally tortures it with multiple write/read/erase patterns before the final erase.
- `ubi_io_is_bad()` and `ubi_io_mark_bad()` wrap MTD bad-block queries and marking, respecting `ubi->bad_allowed` and `ubi->ro_mode`.
- `ubi_io_read_ec_hdr()` / `ubi_io_write_ec_hdr()` operate on `struct ubi_ec_hdr`, fill or validate `UBI_EC_HDR_MAGIC`, `UBI_VERSION`, `ubi->vid_hdr_offset`, `ubi->leb_start`, `ubi->image_seq`, erase counter, and CRC.
- `ubi_io_read_vid_hdr()` / `ubi_io_write_vid_hdr()` operate on `struct ubi_vid_io_buf` / `struct ubi_vid_hdr`, including unaligned VID-header buffer shifting via `ubi->vid_hdr_aloffset`, `ubi->vid_hdr_shift`, and `ubi->vid_hdr_alsize`.
- Internal validators `validate_ec_hdr()` and `validate_vid_hdr()` encode the media-format invariants defined in `ubi-media.h`.
- Self-check helpers (`self_check_not_bad`, `self_check_peb_ec_hdr`, `self_check_peb_vid_hdr`, `self_check_write`, `ubi_self_check_all_ff`) are gated by debug knobs and can allocate temporary buffers.

## Control Flow

Reads first verify the PEB is not known bad, deliberately perturb the first byte of the destination buffer, then call `mtd_read()` with retry handling. Correctable bitflips are returned as `UBI_IO_BITFLIPS`; uncorrectable ECC errors propagate as `-EBADMSG` unless converted to `-EIO` for short reads.

Writes verify read-write mode, bounds, flash alignment, bad-block state, and that the target range is erased. Data-area writes additionally check existing EC and VID headers. After `mtd_write()`, debug mode may read back the data and ensure the remainder of the PEB remains all `0xFF`, preserving UBI's sequential-write assumption.

Header reads are layered on `ubi_io_read()`. EC and VID routines first distinguish missing all-`0xFF` headers from corrupted magic, then check CRC, then validate semantic fields. If MTD reported bitflips or ECC problems but the CRC is valid, the function returns `UBI_IO_BITFLIPS` so higher layers can scrub the PEB.

Erase flow uses `ubi_io_sync_erase()`: check bad/read-only state, optionally invalidate EC/VID magic on byte-writable NOR through `nor_erase_prepare()`, run torture if requested, then call `do_sync_erase()` and verify all bytes are erased.

## Dependencies

This file depends on Linux MTD core APIs (`mtd_read`, `mtd_write`, `mtd_erase`, `mtd_block_isbad`, `mtd_block_markbad`, ECC/bitflip helpers), CRC32, UBI debug/fault-injection helpers from `debug.h`, and media constants/structures from `ubi-media.h`. It uses `struct ubi_device` layout fields from `ubi.h` to translate PEB numbers and header offsets into MTD addresses.

## Integration Points

Attach, EBA, volume table, update, fastmap, and wear-leveling code call this layer whenever they need physical flash access. `wl.c` uses erase and bad-block APIs during erase work and bad PEB retirement. `vtbl.c` and attach logic rely on EC/VID header return codes to classify empty, corrupted, scrub-needed, or valid PEBs. `ubi_io_read_data()` and `ubi_io_write_data()` inline wrappers in `ubi.h` convert logical-data offsets to physical offsets using `ubi->leb_start`.

## Risks

The error-code vocabulary is subtle: `UBI_IO_FF`, `UBI_IO_FF_BITFLIPS`, `UBI_IO_BAD_HDR`, `UBI_IO_BAD_HDR_EBADMSG`, `UBI_IO_BITFLIPS`, `-EBADMSG`, and `-EIO` drive different recovery paths. Header offset and alignment calculations are fragile for NAND sub-pages and unaligned VID headers. NOR invalidation intentionally writes zeroes before erase and must preserve attach-time recovery semantics during power cuts. Debug self-checks allocate buffers and perform extra reads, so they can alter timing and must not be confused with normal-path behavior.

## Test/Build Signals

Build coverage requires UBI and MTD enabled, with optional debug and fastmap configurations exercising extra branches. Runtime signals include successful attach of empty and populated UBI images, correct detection of all-`0xFF` headers, CRC failures, bitflip-triggered scrubbing, bad-block marking, and no unexpected read-only transitions. Fault-injection knobs in `ubi->dbg` provide targeted signals for read, write, erase, header, and power-cut paths.
