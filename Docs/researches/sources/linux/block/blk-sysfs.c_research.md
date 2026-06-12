# Research: sources/linux/block/blk-sysfs.c

## Purpose
Implements sysfs exposure and registration for block request queues. It defines queue attributes, translates reads and writes into queue or queue-limit updates, and coordinates queue/debugfs/crypto/elevator registration and teardown.

## Important APIs/data structures
The core data structure is `struct queue_sysfs_entry`, which pairs a sysfs attribute with show/store handlers for either raw queue state or `struct queue_limits` updates. Major entry points are `blk_register_queue()` and `blk_unregister_queue()`. Important helper families include attribute show/store functions such as `queue_requests_store()`, `queue_async_depth_store()`, `queue_ra_store()`, `queue_max_sectors_store()`, `queue_zoned_qd1_writes_store()`, `queue_io_timeout_store()`, and `queue_wc_store()`, plus the generic dispatchers `queue_attr_show()` and `queue_attr_store()`.

## Control flow
The file declares many attribute handlers, then groups them into `queue_attrs` and `blk_mq_queue_attrs`. Reads dispatch through `queue_attr_show()`, which either calls a plain show handler or takes `q->limits_lock` around a limit-based show. Writes dispatch through `queue_attr_store()`: plain queue-state stores call their handler directly, while limit-based stores begin with `queue_limits_start_update(q)`, mutate the temporary limits struct through `store_limit`, and finish via `queue_limits_commit_update_frozen()`. More invasive operations freeze or quiesce the queue explicitly, such as `queue_requests_store()` resizing tags and `queue_zoned_qd1_writes_store()` toggling zoned write policy. `blk_register_queue()` creates the `queue` kobject, registers blk-mq sysfs if relevant, sets up debugfs, independent access ranges, crypto sysfs, and default elevator state, then emits uevents and switches `q_usage_counter` into normal per-cpu mode. `blk_unregister_queue()` performs the reverse teardown in ordering that prevents new sysfs activity while dependent objects are removed.

## Dependencies
Depends on block core types plus backing-dev, blktrace, debugfs, blk-mq sysfs/debugfs helpers, scheduler code, rq-qos, WBT, blk-cgroup, throttle, and queue-limit update helpers from `blk-settings.c`.

## Integration points
This is the user-visible control surface for many queue properties. It integrates with blk-mq tag resizing, elevator switching, queue-limit validation/commit, zoned-device behavior, crypto sysfs registration, independent access range registration, and debugfs/trace setup. Drivers surface most tunables through this layer by populating queue capabilities and callbacks elsewhere.

## Risks
Sysfs writes can change live queue behavior, so ordering and locking are critical. The file is careful about avoiding lock inversions during `nr_requests` updates and about freezing/quiescing around sensitive changes. Incorrect visibility rules could expose attributes on unsupported queues, and weak validation in store handlers would let users request impossible limits or scheduling states.

## Test/build signals
Build signals are strong because block devices rely on queue registration to appear correctly in sysfs. Runtime confidence comes from creating/removing disks cleanly, reading and writing queue attributes without deadlocks, correct uevent emission, and successful interactions with schedulers, debugfs, crypto, zoned mode, and queue-limit updates.
