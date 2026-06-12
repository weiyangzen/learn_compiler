# Research: sources/linux/drivers/md/raid0.c

## Purpose

`raid0.c` implements the Linux MD RAID0 personality: array setup, stripe-zone construction, bio-to-device mapping, discard handling, takeover from selected layouts, status reporting, and module registration. RAID0 provides striping without redundancy, so device failure is terminal for the array and the file focuses on deterministic address translation plus validation of member geometry.

## Important APIs/Data Structures

- `default_layout` is a module parameter used only when assembling multi-zone arrays without an explicit persisted layout.
- `create_strip_zones()` builds the runtime `struct r0conf`: it rounds member sizes to chunk boundaries, validates chunk/block-size compatibility, creates `strip_zone` entries for equal-size bands, and fills the flattened zone/device table.
- `find_zone()` locates the `struct strip_zone` containing an array sector and converts the sector into a zone-relative offset.
- `map_sector()` maps a logical sector within a zone to an `md_rdev` and device-relative sector offset, with a fast path for power-of-two chunk sizes.
- `raid0_make_request()` is the MD request entry point. It handles flushes, discards, chunk-boundary splitting, and normal remap/submission.
- `raid0_handle_discard()` expands a logical discard over the affected zone and submits per-device discard ranges.
- `raid0_personality` exports this implementation through the MD personality callbacks.

## Control Flow

Startup enters `raid0_run()`, which rejects missing chunk sizes and bitmap-backed arrays, applies queue limits for non-DM arrays, creates strip zones unless takeover already prepared `mddev->private`, computes array size with `raid0_size()`, dumps debug zone information, and registers integrity metadata.

Normal I/O enters `raid0_make_request()`. Pref flushes can be handled by `md_flush_request()`. Discards are diverted to `raid0_handle_discard()`. Other bios are split so no submitted bio crosses a RAID chunk boundary, then `raid0_map_submit_bio()` accounts the bio, finds its zone, applies either original or alternate multi-zone mapping rules, checks for broken target devices, rewrites `bi_bdev` and `bi_sector`, traces the remap, validates write-zeroes handling, and submits to the lower block device.

Multi-zone layout selection happens in `create_strip_zones()`. Single-zone arrays or arrays whose second zone has one device use the original layout. Otherwise the code requires an explicit `mddev->layout`, or `raid0.default_layout`, to choose between `RAID0_ORIG_LAYOUT` and `RAID0_ALT_MULTIZONE_LAYOUT`. Original layout also computes each later zone's `disk_shift` so mapping can preserve legacy disk order.

Takeover flows are routed by `raid0_takeover()`. RAID4/RAID5 takeover requires a degraded parity disk in the expected slot/layout, RAID10 takeover requires near=2/far=1 with every mirror already degraded, and RAID1 takeover requires all but one mirror failed. Each takeover adjusts `mddev` transition fields, clears unsupported flags, sets `resync_offset = MaxSector`, and prebuilds strip zones.

## Dependencies

This file depends on MD core services from `md.h` for device iteration, personality registration, accounting, error handling, integrity registration, queue-limit stacking, flush handling, and takeover state. It depends on `raid0.h` for `struct r0conf`, `struct strip_zone`, and layout constants. It includes `raid5.h` only for RAID4/5 takeover layout constants. It uses block-layer bio helpers, queue limits, discard helpers, tracepoints, and kernel allocation APIs.

## Integration Points

- MD core invokes `raid0_personality.make_request`, `.run`, `.free`, `.status`, `.size`, `.takeover`, `.quiesce`, and `.error_handler`.
- Lower block devices receive rewritten bios through `submit_bio_noacct()` or discard bios through `md_submit_discard_bio()`.
- Queue limits are stacked from member devices in `raid0_set_limits()`, constraining max sectors, write-zeroes, atomic-write feature propagation, logical block size, and chunk-aligned I/O hints.
- Takeover code integrates with MD reshape state by setting `new_level`, `new_layout`, `new_chunk_sectors`, `delta_disks`, and unsupported feature flags.

## Risks

- Multi-zone arrays are layout-sensitive. If neither on-disk layout nor `raid0.default_layout` disambiguates legacy behavior, assembly fails to avoid silent data misplacement.
- `find_zone()` ends in `BUG()` if a sector is outside all zones, so callers rely on MD size accounting and request splitting to prevent invalid logical sectors.
- RAID0 has no redundancy. `raid0_error()` marks the array broken on any member failure.
- Discard mapping has separate original-layout disk-shift arithmetic; off-by-one errors around zone boundaries or chunk edges would discard the wrong physical sectors.
- `create_strip_zones()` mutates `rdev->sectors` by rounding down to chunk boundaries, so consumers must treat the adjusted size as authoritative for RAID0 mapping.

## Test/Build Signals

- Build coverage should compile this file as the `raid0` MD personality module and catch callback signature, queue-limit, and bio API drift.
- Runtime signals include successful assembly of single-zone equal-size arrays, multi-zone arrays with explicit layout, and failure when multi-zone layout is ambiguous.
- I/O tests should include reads/writes crossing chunk boundaries to confirm splitting, discards spanning a zone boundary, non-power-of-two chunk sizes, and broken-device error paths.
- Takeover validation should exercise accepted RAID4/5, RAID10, and RAID1 cases plus rejected layouts and non-degraded inputs.
