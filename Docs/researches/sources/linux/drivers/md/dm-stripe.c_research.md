# Research: sources/linux/drivers/md/dm-stripe.c

## Purpose
`dm-stripe.c` implements the `striped` device-mapper target. It maps a logical device across multiple underlying devices in fixed-size chunks, handles flush/discard/write-zeroes fanout, reports per-stripe health, emits table/status output, supports DAX forwarding when available, and raises table events when repeated I/O errors suggest a stripe device has failed.

## Important APIs/Data Structures
- `struct stripe` stores one destination device, its physical start sector, and an atomic error count.
- `struct stripe_c` is the target context: stripe count, chunk size, computed shifts for power-of-two fast paths, stripe width, target pointer, event work item, and flexible array of stripes.
- `stripe_map_sector()` calculates the target stripe and physical sector for normal I/O.
- `stripe_map_range()` maps discard/secure erase/write-zeroes subranges to a selected stripe.
- `stripe_target` registers the target version, features, constructor/destructor, map, end I/O, status, iterate-devices, I/O hints, and DAX methods.

## Control Flow
`stripe_ctr()` validates argument count, stripe count, chunk size, target length divisibility by stripes and chunk size, allocates context, initializes work, sets max I/O length to chunk size, configures flush/discard/secure erase/write-zeroes bio counts, records power-of-two shifts, and opens each destination device with `dm_get_device()`.

Normal `stripe_map()` handles flushes by selecting the target bio number's stripe, handles discard-like operations by mapping only the range belonging to that target stripe, and otherwise calls `stripe_map_sector()` to choose a stripe and sector. End I/O ignores success, readahead errors, and unsupported-operation errors; other errors increment matching stripe device counters and queue an event until the threshold is reached.

Status emits INFO health characters, TABLE reconstruction data, or IMA fields. `stripe_iterate_devices()` exposes each underlying device range to the table layer. `stripe_io_hints()` sets chunk sectors, I/O minimum/optimal sizes, and rounded discard limits. Module init creates a workqueue and registers the target; exit unregisters and destroys the workqueue.

## Dependencies
The file depends on the DM target API, `dm.h`, block bio helpers, DAX APIs under `CONFIG_FS_DAX`, workqueues, atomics, and queue-limit stacking via target callbacks. It uses `dm_table_event()` to notify userspace on error-count transitions.

## Integration Points
- `dm-table.c` calls constructor, iterate-devices, I/O hints, status, and destructor during table load, limit calculation, status, and unload.
- DM core splits flush/discard/write-zeroes bios according to `ti->num_*_bios`; `dm_bio_get_target_bio_nr()` selects which stripe copy is being mapped.
- DAX operations are forwarded to the DAX device corresponding to the mapped stripe.

## Risks
- Target length must be divisible by stripe count and chunk size; otherwise mapping math would expose uneven device ranges.
- Non-power-of-two stripe or chunk counts use `sector_div()` and need careful 64-bit sector handling.
- Discard-like range mapping can complete a bio without remapping when the selected stripe has no covered range.
- Error event matching compares formatted `major:minor` device names to stripe device names; incorrect naming would miss error accounting.
- DAX direct access assumes the logical page maps entirely to one stripe.

## Test/Build Signals
- Build should pass with and without `CONFIG_FS_DAX`.
- Table load tests should reject invalid stripe counts, chunk sizes, lengths, and missing destination pairs.
- I/O tests should verify logical-to-physical striping across devices, flush fanout, and discard/write-zeroes range splitting.
- Error injection should increment stripe error counts and eventually suppress further events after the threshold.
