# Research: sources/linux/drivers/md/raid0.h

## Purpose

`raid0.h` declares the private runtime structures used by the MD RAID0 personality. It captures the stripe-zone model needed when member devices have unequal sizes and records the layout compatibility mode used by `raid0.c`.

## Important APIs/Data Structures

- `struct strip_zone` describes one contiguous logical zone:
  - `zone_end` is the logical end sector of the zone.
  - `dev_start` is the starting sector offset on each participating real device.
  - `nb_dev` is the count of devices participating in the zone.
  - `disk_shift` records the starting disk used by the original multi-zone layout.
- `enum r0layout` distinguishes `RAID0_ORIG_LAYOUT` from `RAID0_ALT_MULTIZONE_LAYOUT`.
- `struct r0conf` is the RAID0 private configuration:
  - `strip_zone` is an array of zone descriptors.
  - `devlist` is a flattened two-dimensional mapping from zone index and disk index to `struct md_rdev *`.
  - `nr_strip_zones` is the number of zones.
  - `layout` is the chosen multi-zone mapping rule.

## Control Flow

This header has no executable control flow. Its fields are populated in `raid0.c:create_strip_zones()`, read by `find_zone()`, `map_sector()`, `raid0_handle_discard()`, and freed by `raid0_free()`. The comments document the historical layout split: Linux 3.14 changed multi-zone mapping behavior, so runtime layout selection must preserve the correct interpretation for arrays with uneven devices.

## Dependencies

The declarations assume kernel MD/block types such as `sector_t` and `struct md_rdev` are already visible through the including C file. The only direct include protection is the `_RAID0_H` guard.

## Integration Points

- `raid0.c` includes this header as the authoritative definition of RAID0 private state.
- MD core stores a `struct r0conf *` in `mddev->private`; callbacks then recover it and use `devlist` plus `strip_zone` for logical-to-physical mapping.
- Layout values interact with persisted `mddev->layout` and the `raid0.default_layout` module parameter.

## Risks

- `devlist` is intentionally flattened; every user must apply the same index formula using the first zone's device count as the stride.
- `disk_shift` is meaningful for original multi-zone layout only, but it shares the generic `strip_zone` structure and must be ignored in the alternate layout.
- The layout enum values are externally meaningful because they preserve compatibility with historical on-disk interpretation.

## Test/Build Signals

- Compile coverage should catch mismatches between `raid0.c` allocation/indexing and this header's structure fields.
- Functional coverage should focus on unequal-device arrays where multiple `strip_zone` entries and layout selection are observable.
- Tests comparing original versus alternate layout mappings should verify `disk_shift` and `dev_start` behavior at zone boundaries.
