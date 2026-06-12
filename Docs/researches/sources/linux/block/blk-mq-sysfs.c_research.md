# Research: sources/linux/block/blk-mq-sysfs.c

## Purpose
This file manages the sysfs representation of blk-mq queues, hardware contexts, and software contexts. It creates the `mq` subtree under a disk device and publishes a small, stable set of mq attributes such as tag counts and CPU affinity lists.

## Important APIs/Data Structures
The central helper type is `struct blk_mq_hw_ctx_sysfs_entry`, which pairs an attribute with an hctx-specific show callback. Public lifecycle routines are `blk_mq_hctx_kobj_init()`, `blk_mq_sysfs_init()`, `blk_mq_sysfs_deinit()`, `blk_mq_sysfs_register()`, `blk_mq_sysfs_unregister()`, `blk_mq_sysfs_register_hctxs()`, and `blk_mq_sysfs_unregister_hctxs()`. The file also defines the `kobj_type` instances for queue, ctx, and hctx objects and exposes default hctx attributes `nr_tags`, `nr_reserved_tags`, and `cpu_list`.

## Control Flow
Initialization starts with `blk_mq_sysfs_init()`, which initializes the queue kobject and each per-CPU context kobject, taking a reference on the shared queue object for each ctx. Registration later adds the queue’s `mq` kobject below the disk device, emits a `KOBJ_ADD` event, and iterates over all hardware contexts to add hctx and ctx child kobjects. On errors, it unregisters already-added objects in reverse order. Unregistration removes child kobjects under the tag-set lock, emits `KOBJ_REMOVE`, and deletes the queue-level kobject. Release callbacks free the dynamic structures only after the corresponding kobjects reach zero references.

## Dependencies
The implementation depends on kobject/sysfs infrastructure, blk-mq queue and hctx storage, cpumask formatting, `sbitmap_free()` for hctx context maps, and queue/tag-set locking. It assumes blk-mq object lifetimes are coordinated so that sysfs teardown happens before final memory release.

## Integration Points
This file is the sysfs-facing counterpart to blk-mq queue setup. Disk registration calls it to surface mq state to userspace, while queue reconfiguration paths use the hctx-specific register/unregister helpers when hardware contexts change. Its visible attributes are consumed by administrators and tooling that inspect queue topology and tag capacity.

## Risks
Kobject lifetimes are the main complexity here. The code carefully ties ctx objects to the parent `ctxs` container and hctx objects to separately freed allocations, so ordering bugs could become use-after-free or leaked references. Registration also runs under the tag-list lock, meaning any future attribute callbacks or setup changes must avoid lock inversions with queue or elevator locking.

## Test/Build Signals
Build signals are successful linkage against kobject/sysfs APIs and blk-mq types. Runtime signals include creation of `/sys/block/<disk>/mq/` with per-hctx directories, readable `nr_tags`, `nr_reserved_tags`, and `cpu_list` files, correct `KOBJ_ADD` / `KOBJ_REMOVE` events, and clean disappearance of the subtree when the queue unregisters.
