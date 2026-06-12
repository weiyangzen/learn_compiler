# Research: sources/linux/drivers/md/dm-vdo/io-submitter.c

## Purpose
`io-submitter.c` routes VDO bios to dedicated bio work queues so storage submission can block or batch without stalling other VDO threads. It also opportunistically merges adjacent data VIO bios before submission.

## Important APIs and Data Structures
- Public functions: `vdo_make_io_submitter()`, `vdo_cleanup_io_submitter()`, `vdo_free_io_submitter()`, `vdo_submit_vio()`, `vdo_submit_data_vio()`, `__submit_metadata_vio()`, and `vdo_submit_metadata_vio_wait()`.
- `struct bio_queue_data` owns a work queue, blk plug, merge map, mutex, and queue number for one bio-submission lane.
- `struct io_submitter` stores the number of active bio queues, flush/data rotation interval, and flexible array of queue data.
- Merge tracking uses an `int_map` keyed by head and tail bio sector for each pending merged list.

## Control Flow
- Bio queues start and finish with `blk_start_plug()`/`blk_finish_plug()` through a `vdo_work_queue_type`.
- `vdo_submit_data_vio()` initializes a one-bio list and tries `try_bio_map_merge()`. Adjacent same-priority same-direction bios merge into either a previous tail or next head; otherwise the VIO is launched to its bio zone for `submit_data_vio()`.
- `submit_data_vio()` extracts the merged bio list under the queue mutex, removes head/tail entries from the map, and submits each bio with stats and backing-device assignment.
- Metadata submission resets completion state, prepares a bio with `vio_reset_bio_with_size()`, sets the completion callback to `vdo_submit_vio()` on the bio-zone thread, and launches by priority.
- `vdo_submit_metadata_vio_wait()` is the early/bootstrap synchronous path using `submit_bio_wait()`.

## Dependencies
- Kernel block layer: `bio`, `blk_plug`, `submit_bio_noacct()`, `submit_bio_wait()`, operation flags, and status conversion.
- VDO internals: `vio`, `data-vio`, work queues, thread config, stats counters, admin state, backing-device lookup, and priority helpers.
- Utility dependencies: `int-map`, `memory-alloc`, `permassert`, and `logger`.

## Integration Points
- Data path writes and reads call `vdo_submit_data_vio()` after bio preparation.
- Metadata modules call the inline wrappers declared in `io-submitter.h`.
- Statistics in `vdo->stats` are updated for data, metadata, recovery journal, and block-map page-cache bios.
- Work queues are created using `vdo_make_thread()` and later drained by `vdo_finish_work_queue()`.

## Risks
- Merge-map correctness depends on holding `bio_queue_data.lock`; unsynchronized map access would corrupt merge state.
- The merge code intentionally ignores insertion failures beyond logging an assertion, so memory pressure in the map can reduce merge correctness/performance.
- `vdo_cleanup_io_submitter()` uses a signed loop variable over an unsigned count pattern; zero counts must remain handled by the early NULL/no-queues paths.
- Metadata error-handler thread assumptions are documented as fragile if future callers decouple caller and bio endio threads.

## Test/Build Signals
- Build requires VDO work queue, VIO, data VIO, and kernel block APIs.
- Tests should cover no-merge submission, previous-tail merge, next-head merge, priority/direction mismatch, metadata async submission, metadata wait submission, queue construction failure cleanup, and stats counter updates.
