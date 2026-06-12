# Research: sources/linux/block/blk-ia-ranges.c

## Purpose
`blk-ia-ranges.c` manages “independent access ranges” for a disk: contiguous LBA regions that can be accessed independently for concurrent positioning. The file validates those ranges, stores them on `gendisk`, and exposes them to user space through queue sysfs.

## Important APIs And Data Structures
- `struct blk_independent_access_ranges`: parent object containing a kobject, range count, registration state, and flexible array of `struct blk_independent_access_range`.
- `struct blk_independent_access_range`: carries `sector`, `nr_sectors`, and an embedded kobject for sysfs.
- Sysfs helpers: `blk_ia_range_sector_show()`, `blk_ia_range_nr_sectors_show()`, `blk_ia_range_sysfs_show()`.
- Registration APIs: `disk_register_independent_access_ranges()`, `disk_unregister_independent_access_ranges()`, `disk_alloc_independent_access_ranges()`, `disk_set_independent_access_ranges()`.
- Validation helpers: `disk_find_ia_range()`, `disk_check_ia_ranges()`, `disk_ia_ranges_changed()`.

## Control Flow
Callers first build a candidate descriptor with `disk_alloc_independent_access_ranges()`, fill its ranges, then pass it to `disk_set_independent_access_ranges()`. That function takes `q->sysfs_lock`, validates that ranges are non-empty, non-overlapping, contiguous from sector 0 to disk capacity, and then compares them against the current configuration. If unchanged, it frees the new copy and exits.

If the configuration changed, `disk_set_independent_access_ranges()` unregisters any existing sysfs tree, swaps in the new descriptor, and re-registers it immediately if the queue is already live. Registration creates `/sys/block/<disk>/queue/independent_access_ranges/` plus one child directory per range exposing `sector` and `nr_sectors`.

Teardown mirrors registration. Individual child kobjects use a no-op release because the entire range array is freed as one allocation from the parent release callback once all children have been deleted.

## Dependencies
- `gendisk` and `request_queue` sysfs registration state.
- Kobject/sysfs infrastructure.
- Queue `sysfs_lock` for serialization against queue registration and revalidation.

## Integration Points
- Disk revalidation code can update independent access ranges dynamically by calling `disk_set_independent_access_ranges()`.
- User space discovers concurrency geometry through the exported sysfs tree.
- The implementation is self-contained and does not rely on other block-layer control paths beyond queue registration state.

## Risks
- Validation mutates the range array by swapping entries into sorted sector order; callers must not assume original ordering is preserved.
- The model requires full coverage of disk capacity with no holes; partial descriptions are rejected.
- Kobject ownership is delicate because children are freed with the parent allocation, so registration and deletion ordering must remain exact.

## Test/Build Signals
- Build signals: exported APIs indicate external disk drivers can opt in.
- Runtime signals: warnings for non-contiguous ranges or ranges not matching device capacity.
- Useful tests cover valid sorted/unsorted input, overlap and hole rejection, update-without-change elision, and live sysfs replacement during queue revalidation.
