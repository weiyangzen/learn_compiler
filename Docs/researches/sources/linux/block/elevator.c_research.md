# Research: sources/linux/block/elevator.c

## Purpose
`elevator.c` is the block layer’s elevator / I/O scheduler core for blk-mq queues. It manages scheduler registration, lookup, sysfs switching, per-queue elevator objects, request merge helpers, request hash/RB-tree utilities, and default scheduler selection.

## Important APIs/data structures
- Global scheduler registry:
  - `elv_list`
  - `elv_list_lock`
- Per-queue core object allocation:
  - `elevator_alloc()`
  - `elevator_release()`
  - `elevator_exit()`
- Registration API:
  - `elv_register()`
  - `elv_unregister()`
- Switching/default-selection API:
  - `elevator_set_default()`
  - `elevator_set_none()`
  - `elv_update_nr_hw_queues()`
  - sysfs helpers `elv_iosched_show()` and `elv_iosched_store()`
- Merge helpers:
  - `elv_bio_merge_ok()`
  - `elv_merge()`
  - `elv_attempt_insert_merge()`
  - `elv_merged_request()`
  - `elv_merge_requests()`
- Request-hash helpers:
  - `elv_rqhash_add()`
  - `elv_rqhash_del()`
  - `elv_rqhash_reposition()`
  - `elv_rqhash_find()`
- RB-tree helpers:
  - `elv_rb_add()`
  - `elv_rb_del()`
  - `elv_rb_find()`
  - `elv_rb_former_request()`
  - `elv_rb_latter_request()`
- Internal scheduler-change state:
  - `struct elv_change_ctx` from `elevator.h`

## Control flow
- Registration:
  - `elv_register()` validates mandatory scheduler ops, optionally creates an ICQ slab cache, ensures the name is unique, and adds the scheduler to the global list.
  - `elv_unregister()` removes the scheduler and destroys the ICQ cache after an `rcu_barrier()`.
- Per-queue setup:
  - `elevator_alloc()` creates an `elevator_queue`, takes a module reference on the type, initializes the kobject, hash table, sysfs lock, and stores scheduler-specific resources.
  - `elv_register_queue()` attaches the `iosched` kobject under the disk queue kobject, creates scheduler sysfs files, emits a uevent, and registers debugfs.
  - `elv_unregister_queue()` removes that surface and unregisters debugfs.
- Merge path:
  - `elv_merge()` first honors queue-level nomerge/noxmerge policy, then tries the `q->last_merge` one-hit cache, then the request hash for backmerge, then scheduler-specific merge hooks.
  - `elv_attempt_insert_merge()` tries to merge a newly created request into existing requests using the same fast paths and may loop if repeated backmerges become possible.
  - `elv_merged_request()` and `elv_merge_requests()` notify scheduler ops and keep the request hash plus `q->last_merge` coherent.
- Scheduler switching:
  - `elv_iosched_store()` parses a scheduler name from sysfs, optionally requests the module, looks up the type, trylocks `update_nr_hwq_lock`, and calls `elevator_change()`.
  - `elevator_change()` may preallocate scheduler resources, freezes the queue, cancels dispatch work, switches under `elevator_lock`, unfreezes, and then handles unregistering the old queue kobject / registering the new one.
  - `elevator_switch()` performs the in-core scheduler detach/attach while the queue is already frozen and usually quiesced.
  - `elv_update_nr_hw_queues()` reattaches a scheduler after tag-set hardware queue count changes.
- Default selection:
  - `elevator_set_default()` clears the “no switch” flag and, unless the tag set opts out, chooses `mq-deadline` only for single-queue or shared-tag devices.
  - `elevator_set_none()` explicitly switches to no scheduler.

## Dependencies
- blk-mq scheduler framework and scheduler resource helpers.
- Block merge helpers and request metadata from `blk.h`.
- Sysfs/kobject infrastructure.
- Debugfs registration helpers.
- Module loading (`request_module`) and module references on scheduler types.
- I/O context support (`ioc_clear_queue()` and optional ICQ caches).

## Integration points
- Scheduler implementations register an `elevator_type` described in `elevator.h`.
- Request submission and merge paths call into `elv_merge()` and related helpers.
- Queue lifecycle code uses default selection, queue registration, and hardware-queue-update reattachment.
- Userspace controls scheduler choice through the `iosched` sysfs attribute under each queue.

## Risks
- Queue switching is lifecycle-heavy: it mixes scheduler resource allocation, queue freeze/quiesce, work cancellation, kobject registration, and debugfs updates. Reordering mistakes here can leave a queue with no scheduler, leaked resources, or dangling sysfs/debugfs state.
- The merge fast paths rely on `q->last_merge` and the request hash staying coherent with request mutations. Missing reposition/removal calls can cause stale merge candidates or hash corruption.
- Sysfs switching uses a trylock to avoid a documented lock inversion with kernfs active references during disk deletion. That means user writes can fail with `-EBUSY` in legitimate races.
- The legacy `elevator=` kernel parameter is intentionally inert now; boot-time users expecting old behavior will be surprised.

## Test/build signals
- Exported symbols cover merge helpers, request-hash/RB helpers, and registration APIs.
- Runtime/user-visible signals:
  - `queue/iosched` sysfs show/store
  - scheduler kobject uevents
  - debugfs registration/unregistration
- Informational printk on scheduler registration and warnings when a switch fails or default setup cannot initialize `mq-deadline`.
- `__setup("elevator=", ...)` warns that the kernel parameter no longer has effect.
