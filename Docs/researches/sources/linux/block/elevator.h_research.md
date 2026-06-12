# Research: sources/linux/block/elevator.h

## Purpose
`elevator.h` defines the internal scheduler interface used by `elevator.c`, blk-mq scheduler implementations, and merge logic. It describes scheduler ops, queue objects, scheduler-change context, hash/RB helper contracts, and registration/switching entry points.

## Important APIs/data structures
- `enum elv_merge`: merge result values used throughout request/bio merge handling.
- `struct elevator_tags`: scheduler-owned blk-mq tags, including support for shared tags at index 0.
- `struct elevator_resources`: bundle of scheduler-specific opaque data and scheduler tags used during attach/switch.
- `struct elv_change_ctx`: state for switching schedulers. Tracks target name, uevent policy, old/new queue objects, scheduler type, and preallocated resources.
- `struct elevator_mq_ops`: scheduler callback table. Key hooks include:
  - initialization/teardown: `init_sched`, `exit_sched`, `init_hctx`, `exit_hctx`, `alloc_sched_data`, `free_sched_data`
  - merge path: `allow_merge`, `bio_merge`, `request_merge`, `request_merged`, `requests_merged`
  - dispatch path: `insert_requests`, `dispatch_request`, `has_work`, `requeue_request`
  - request lifecycle: `limit_depth`, `prepare_request`, `finish_request`, `completed_request`
  - traversal and ICQ hooks: `former_request`, `next_request`, `init_icq`, `exit_icq`
- `struct elevator_type`: scheduler type registration object with ops, names/alias, module owner, optional ICQ cache info, and optional debugfs attribute tables.
- `struct elevator_queue`: per-request-queue attached scheduler instance with type pointer, tags, scheduler-private data, kobject, sysfs lock, flags, and merge hash table.
- Public/internal function declarations:
  - merge helpers `elv_merge()`, `elv_merge_requests()`, `elv_merged_request()`, `elv_attempt_insert_merge()`
  - request adjacency `elv_former_request()`, `elv_latter_request()`
  - registration `elv_register()`, `elv_unregister()`
  - sysfs switching `elv_iosched_show()`, `elv_iosched_store()`
  - request-hash and RB-tree helpers
  - debugfs hooks `blk_mq_sched_reg_debugfs()` / `unreg`

## Control flow
- Scheduler implementations fill an `elevator_type`, register it with `elv_register()`, and provide the mandatory `finish_request`, `insert_requests`, and `dispatch_request` hooks enforced by the core.
- Queue attach/switch code allocates `elevator_resources`, constructs an `elevator_queue`, and stores scheduler-private data in `elevator_data`.
- Merge flow is cooperative: generic block code calls `elv_merge()`, which may invoke `allow_merge`, `request_merge`, and merge-notification hooks defined here.
- Completion and dispatch flow rely on the callback table rather than direct knowledge of any specific scheduler implementation.
- Module references are managed through `elevator_tryget()`, `__elevator_get()`, and `elevator_put()`.

## Dependencies
- blk-mq core types (`blk-mq.h`, `blk_mq_hw_ctx`, `blk_mq_alloc_data`, `blk_mq_tags`).
- Optional debugfs attribute types when `CONFIG_BLK_DEBUG_FS` is enabled.
- Module ownership/lifetime APIs.
- Request and bio structures from the block core.

## Integration points
- Included by `elevator.c` and by scheduler implementations such as `mq-deadline`, `bfq`, or others in the block tree.
- Defines the stable core-to-scheduler ABI within the kernel.
- Its `struct elv_fs_entry` schema underpins per-scheduler sysfs files attached to the queue’s `iosched` kobject.
- The `elevator_queue.hash` and helper declarations tie directly into generic merge fast paths in `elevator.c`.

## Risks
- This header is effectively an ABI for in-tree schedulers. Changing callback semantics or structure layout has broad impact.
- Many callbacks are optional, but a few are mandatory; the distinction is enforced in the core, not in the type system, so mistakes show up only at registration time.
- The scheduler-change context combines old/new state and preallocated resources. Misuse across switch paths can leak scheduler resources or double-free them.

## Test/build signals
- Compile-time signals:
  - `ELV_NAME_MAX`
  - `ELV_HASH_BITS`
  - scheduler flags like `ELEVATOR_FLAG_REGISTERED`
- Runtime validation comes mainly from `elv_register()` checks and whether schedulers expose expected sysfs/debugfs surfaces after attachment.
- This header’s declarations align closely with exported functions in `elevator.c`, making missing or mismatched implementations easy to detect at link time.
