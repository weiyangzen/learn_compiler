# Research: sources/linux/drivers/md/dm-unstripe.c

## Purpose

This file implements the Device Mapper `unstriped` target. It exposes one stripe from an already striped device as a linear virtual device by translating incoming sectors to the corresponding stripe positions on the underlying device.

## Important APIs/Data Structures

- `struct unstripe_c` is the target context. It stores the underlying `dm_dev`, physical start offset, total stripe count, selected stripe number, stripe width/offset, chunk size, and optional chunk-size shift for power-of-two chunks.
- `unstripe_ctr()` parses the table arguments: number of stripes, chunk size, selected stripe number, device path, and device offset.
- `map_to_core()` translates a target-relative sector to the sector in the selected underlying stripe before adding `physical_start`.
- `unstripe_map()` remaps bios to the underlying block device and translated sector.
- `unstripe_status()`, `unstripe_iterate_devices()`, and `unstripe_io_hints()` expose table reconstruction, device coverage, and chunk-size hints.
- `unstripe_target` registers the target as `unstriped` with version `1.1.0` and `DM_TARGET_NOWAIT`.

## Control Flow

- Construction validates exactly five arguments, allocates context, parses numeric fields, opens the striped device with the table mode, parses the offset, computes `unstripe_offset`, `unstripe_width`, and `chunk_shift`, verifies target length is divisible by chunk size, and sets the target max I/O length to the chunk size.
- Mapping computes the logical sector's chunk row by division or shift, adds the space occupied by the other stripes in previous rows, adds the chosen stripe offset, then remaps the bio to `physical_start + translated_sector`.
- Destruction releases the underlying device and frees target context.
- Status in table mode emits the original constructor values so the table can be recreated.

## Dependencies

- DM target infrastructure from `dm.h`: target context, device get/put, target offset, max I/O length, status emission, target registration macro, and queue-limit callback types.
- Kernel module support and numeric parsing helpers.
- Block-layer bio device/sector mutation through `bio_set_dev()` and `bio->bi_iter.bi_sector`.

## Integration Points

- Userspace loads the target with a table line equivalent to `<stripes> <chunk_size> <stripe_number> <dev_path> <offset>`.
- The target can be stacked above a striped device to access only one component stripe's logical contents.
- Queue hints set `chunk_sectors` to the chunk size, and max I/O length prevents bios from crossing chunk boundaries where the mapping formula would change.

## Risks

- The stripe-number validation uses `uc->unstripe > uc->stripes && uc->stripes > 1`; callers should verify whether the accepted range matches intended zero-based stripe numbering because `unstripe == stripes` is not rejected by that condition.
- Arithmetic depends on sector units and target length divisibility by chunk size. Incorrect table sizing can expose partial chunks or wrong stripe rows.
- Non-power-of-two chunk sizes use `sector_div()`, while power-of-two chunks use shifts; both paths must produce identical row numbers.
- `iterate_devices()` reports `ti->len` starting at `physical_start`, but the mapped sectors are sparse across the striped backing device; consumers of device extents must understand this target-specific mapping.

## Test/Build Signals

- Build signal: `module_dm(unstripe)` should register the `unstriped` target and module alias `dm-unstriped`.
- Constructor signal: invalid argument count, zero stripes, zero chunk size, invalid stripe number, invalid device path, invalid offset, non-divisible target length, and max-I/O setup failure should reject the table.
- Mapping signal: for several stripe counts, chunk sizes, selected stripes, and offsets, sector translation should match the expected deinterleaving formula and should never cross chunk-sized max I/O boundaries.
