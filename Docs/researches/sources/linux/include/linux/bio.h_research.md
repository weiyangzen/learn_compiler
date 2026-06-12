# Research: sources/linux/include/linux/bio.h

## Purpose
This header defines core block I/O bio helpers for segment iteration, allocation, splitting, submission, page mapping, bio lists, biosets, polling, cgroup association, and zoned append detection.

## Important APIs/Data Structures
Important macros and helpers include `BIO_MAX_VECS`, iterator accessors, `bio_sectors()`, `bio_data_dir()`, flag helpers, `bio_has_data()`, `bio_for_each_segment*`, folio iteration, split/trim helpers, `bio_alloc*`, `bio_init/reset/reuse`, `bio_add_page()`, `bio_add_folio()`, vmalloc helpers, submit/wait helpers, page release/dirty helpers, `bio_list`, `bio_set`, `bio_set_polled()`, `bio_is_zone_append()`, and discard allocation helpers.

## Control Flow
Callers allocate or initialize a bio, add page/folio/vector payload, set operation and device, optionally split or chain bios, submit to the block layer, and complete through `bio_endio()`. Iterators expose current data windows, while list helpers queue bios for stacking drivers.

## Dependencies
It depends on mempools, block types, request flags, iov_iter, pages/folios, cgroups, queues, and block-device structures.

## Integration Points
Filesystems, block drivers, device mapper, MD, loop, direct I/O, buffered writeback, discard/write-zeroes paths, polled I/O, and zoned block devices all use these helpers.

## Risks
Risks include advancing iterators for no-data operations, exceeding segment limits, mishandling cloned bios, leaking pinned pages, deadlocking stacking drivers without rescuer biosets, and losing cgroup association on remap.

## Test/Build Signals
Signals include compile coverage for cgroup/zoned configs, bio split/merge tests, direct I/O page pin release, polled I/O nowait behavior, and correct completion status propagation.
