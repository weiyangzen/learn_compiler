# Research: sources/linux/include/uapi/linux/blkzoned.h

## Purpose
`blkzoned.h` defines the UAPI for zoned block device reporting and management. It exposes zone types, zone conditions, report flags, zone descriptor and request structures, and ioctl command numbers for reporting, resetting, opening, closing, finishing, and querying zones.

## Important APIs/data structures
- Zone classification:
  - `enum blk_zone_type` defines conventional, sequential-write-required, and sequential-write-preferred zones.
  - `enum blk_zone_cond` defines zone conditions such as not-write-pointer, empty, implicitly open, explicitly open, closed, read-only, full, offline, and cached-report `ACTIVE`.
  - `enum blk_zone_report_flags` defines output `BLK_ZONE_REP_CAPACITY` and input `BLK_ZONE_REP_CACHED`.
- Descriptors and requests:
  - `struct blk_zone` is a 64-byte zone descriptor with start, length, write pointer, type, condition, non-sequential flag, reset recommendation, capacity, and reserved padding.
  - `struct blk_zone_report` contains a starting sector, an input/output zone count, flags, and a flexible array of zone descriptors.
  - `struct blk_zone_range` identifies a sector range for zone management operations.
- Ioctls:
  - `BLKREPORTZONE` reports zones but treats flags as output-only and is documented as deprecated.
  - `BLKREPORTZONEV2` reports zones and uses flags as both input and output, including cached reports.
  - `BLKRESETZONE`, `BLKOPENZONE`, `BLKCLOSEZONE`, and `BLKFINISHZONE` manage zone state over an aligned range.
  - `BLKGETZONESZ` and `BLKGETNRZONES` query zone size and total zone count.

## Control flow
The ABI supports two main flows:
- Report flow:
  - User space allocates `struct blk_zone_report` followed by space for `nr_zones` descriptors.
  - `sector` selects the first zone to report.
  - On return, `nr_zones` is the actual number of descriptors and `flags` can report descriptor features such as valid capacity.
  - With `BLKREPORTZONEV2`, setting `BLK_ZONE_REP_CACHED` requests cached zone information and may return `BLK_ZONE_COND_ACTIVE` for open or closed active zones.
- Management flow:
  - User space fills `struct blk_zone_range` with a starting 512-byte sector and total sector count.
  - The selected ioctl resets, opens, closes, or finishes all zones in the aligned range.
  - Query ioctls return zone geometry as 32-bit sector counts.

## Dependencies
- Includes `linux/types.h` for fixed-width integer types.
- Includes `linux/ioctl.h` for `_IOR`, `_IOW`, and `_IOWR`.
- All sector fields are expressed in regular 512-byte sector units, regardless of device logical block size.

## Integration points
- Integrates with block-device ioctl handling and the block layer's zoned-device support.
- Matches ZBC, ZAC, and ZNS zone descriptor sizing by keeping `struct blk_zone` at 64 bytes.
- `BLK_ZONE_REP_CACHED` and `BLK_ZONE_COND_ACTIVE` integrate with cached zone reporting in newer kernels while preserving older report behavior.
- User-space storage engines, filesystems, and device-management tools rely on these structures to obey sequential-write constraints.

## Risks
- Unit confusion is high risk: all sectors are 512-byte units, not logical-block units.
- Zone management ranges must be zone-aligned; unaligned ranges should be rejected by handlers.
- `BLKREPORTZONE` is deprecated; new callers should prefer `BLKREPORTZONEV2` when they need input flags.
- Cached reports may return `BLK_ZONE_COND_ACTIVE`, which regular device reports do not return. User space must handle that aggregate condition.
- Flexible-array allocation for `struct blk_zone_report` must account for `nr_zones * sizeof(struct blk_zone)` without overflow.
- Reserved fields should remain zeroed and ignored for forward compatibility.

## Test/build signals
- Compile tests should verify ioctl macros and flexible-array structure declarations.
- ABI tests should assert `sizeof(struct blk_zone) == 64` and check key field offsets.
- Functional tests should cover `BLKREPORTZONE` versus `BLKREPORTZONEV2`, cached reports, valid capacity flags, and all zone-management ioctls.
- Negative tests should cover invalid zone types/conditions in emulated reports, unaligned ranges, overflowed report buffers, and devices without zoned support.
