# Research: sources/linux/rust/kernel/block/mq/tag_set.rs

## Purpose

This file wraps C `struct blk_mq_tag_set` for Rust blk-mq drivers. It initializes the tag set with Rust operation vtables and private request data sizing, pins it because the C structure contains linked-list state, and frees it on drop.

## Important APIs/data structures

- `TagSet<T: Operations>` is a pinned transparent wrapper around `Opaque<bindings::blk_mq_tag_set>`.
- `TagSet::new(nr_hw_queues, num_tags, num_maps)` returns a `PinInit<Self, Error>`.
- `raw_tag_set` exposes the raw pointer for disk allocation.

## Control flow

Construction starts from a zeroed C tag set, fills fields including `ops`, queue count, queue depth, NUMA node, command/private data size, driver data, and map count, then runs `blk_mq_alloc_tag_set` in a pin-init chain. Drop calls `blk_mq_free_tag_set`.

## Dependencies

The file depends on `bindings`, `OperationsVTable`, `RequestDataWrapper`, `Operations`, error helpers, `try_pin_init!`, `Opaque`, `Pin`, `TryInto`, `PhantomData`, and `pin_init` pin/drop macros.

## Integration points

`GenDiskBuilder::build` consumes an `Arc<TagSet<T>>` and passes `raw_tag_set()` to `__blk_mq_alloc_disk`. The `cmd_size` field must match `RequestDataWrapper`, which is initialized by `operations.rs` request callbacks.

## Risks

If `RequestDataWrapper` size cannot fit the C `cmd_size` field, construction fails. The pinned requirement must be respected because moving a live `blk_mq_tag_set` would invalidate C internal lists. Queue depth, map count, and hardware queue count are passed through without local semantic validation.

## Test/build signals

No local tests are defined. Build signals are pin-init type checking, `cmd_size` conversion, and successful linkage against blk-mq allocation/free bindings.
