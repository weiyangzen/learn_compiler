# Research: sources/linux/rust/kernel/block/mq/gen_disk.rs

## Purpose

This file wraps generic disk creation for Rust blk-mq drivers. It provides a builder for queue limits and capacity, allocates a C `gendisk`, registers it with the VFS/block layer, and owns cleanup of disk and queue data.

## Important APIs/data structures

- `GenDiskBuilder` stores rotational flag, logical/physical block size, and capacity in 512-byte sectors.
- Builder methods include `new`, `rotational`, `validate_block_size`, `logical_block_size`, `physical_block_size`, `capacity_sectors`, and `build`.
- `GenDisk<T: Operations>` owns a raw `*mut bindings::gendisk` and an `Arc<TagSet<T>>` to keep the tag set alive.

## Control flow

`build` converts driver queue data into a foreign pointer and protects it with a `ScopeGuard` until disk registration succeeds. It prepares `queue_limits`, calls `__blk_mq_alloc_disk`, installs a mostly empty `block_device_operations` table, writes a null-terminated disk name, sets capacity, and calls `device_add_disk`. On success, the queue-data recovery guard is dismissed and the `GenDisk` owns the disk. On drop, `GenDisk` retrieves `queue.queuedata`, calls `del_gendisk`, and converts the foreign queue data back into owned Rust data for drop.

## Dependencies

The file depends on `bindings`, `Operations`, `TagSet`, error helpers, formatting (`fmt::Arguments`, `Write`, `NullTerminatedFormatter`), `Arc`, `ForeignOwnable`, `ScopeGuard`, and `static_lock_class!`.

## Integration points

`GenDiskBuilder::build` is the final registration step described by `block/mq.rs`. It consumes an `Arc<TagSet<T>>`, preserving tag-set lifetime for the disk, and stores `T::QueueData` in `request_queue.queuedata` for callbacks in `operations.rs`.

## Risks

Queue data lifetime is critical: it is foreign-owned after `into_foreign` and must be recovered exactly once on failure or drop. Disk name formatting can fail if the name does not fit the target buffer. Block size validation restricts values to powers of two between 512 and `PAGE_SIZE`. The `block_device_operations` owner is currently null with a TODO, which may matter for module lifetime policy.

## Test/build signals

There are no local tests. Build signals come from the documented blk-mq example and compile-time compatibility with C bindings. Runtime validation is mostly delegated to C block-layer calls returning errors.
