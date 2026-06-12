# Research: sources/linux/drivers/mtd/ubi/ubi-media.h

## Purpose

`ubi-media.h` defines UBI's on-flash ABI: magic values, format version, erase-counter headers, volume identifier headers, volume table records, layout-volume constants, compatibility flags, and fastmap data structures. These definitions must remain stable for UBI image compatibility.

## Important APIs And Data Structures

- Media constants include `UBI_VERSION`, `UBI_MAX_ERASECOUNTER`, `UBI_CRC32_INIT`, `UBI_EC_HDR_MAGIC`, and `UBI_VID_HDR_MAGIC`.
- Volume/media enums define `UBI_VID_DYNAMIC`, `UBI_VID_STATIC`, volume-table flags (`UBI_VTBL_AUTORESIZE_FLG`, `UBI_VTBL_SKIP_CRC_CHECK_FLG`), and internal-volume compatibility values.
- `struct ubi_ec_hdr` stores per-PEB erase counter, VID/data offsets, image sequence, and header CRC.
- `struct ubi_vid_hdr` stores volume ID, LEB number, type, copy flag, compatibility, static-volume data size/CRC, sequence number, and header CRC.
- `struct ubi_vtbl_record` stores on-flash volume metadata for the duplicated layout volume.
- Fastmap structures (`ubi_fm_sb`, `ubi_fm_hdr`, `ubi_fm_scan_pool`, `ubi_fm_ec`, `ubi_fm_volhdr`, `ubi_fm_eba`) define the optional attach-acceleration format.

## Control Flow

This header does not implement executable flow. Its structure layout determines how `io.c` validates headers, how `vtbl.c` reads and repairs the layout volume, how attach logic resolves duplicate LEBs through sequence numbers and copy flags, and how fastmap code serializes attach snapshots.

## Dependencies

The header depends on byte-order types from `<asm/byteorder.h>` and uses packed big-endian fields for media structures. It is included by `ubi.h`, which makes these constants and structures available to all UBI subsystems.

## Integration Points

The erase counter header is written by `ubi_io_write_ec_hdr()` and read during attach, erase, and self-checking. VID headers are written by EBA/WL paths and interpreted by attach and wear leveling. Volume table records are read and updated by `vtbl.c` and mirrored in `struct ubi_volume`. Fastmap IDs and formats integrate with `wl.c`, `fastmap.c`, and `wl.h`.

## Risks

Any field reorder, size change, endian change, or constant change is an on-flash compatibility break. CRC sizes intentionally exclude the trailing CRC fields, so users must keep `*_SIZE_CRC` definitions aligned with structure layouts. Internal volume IDs are near `0x7fffffff`; conversion helpers must avoid confusing user and internal volume table slots. Fastmap format limits such as `UBI_FM_MAX_BLOCKS` and pool sizes constrain attach behavior.

## Test/Build Signals

Build signals are compile-time size and field references across UBI. Runtime compatibility signals include mounting old UBI images, detecting incompatible versions, validating EC/VID CRCs, reading duplicated layout volumes, applying auto-resize and skip-CRC flags, and attaching via fastmap when enabled.
