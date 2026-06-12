# Research: sources/linux/drivers/md/dm-exception-store.h

## Purpose

`dm-exception-store.h` defines the internal Device Mapper snapshot exception-store contract. It describes exception records, the pluggable store operation table, the store instance state, chunk-number helpers, device-size helpers, and initialization entry points for persistent and transient snapshot stores.

## Important APIs/Data Structures

- `typedef sector_t chunk_t` is the chunk-number type used by snapshot metadata.
- `struct dm_exception` maps an `old_chunk` to a `new_chunk`; the upper bits of `new_chunk` can encode a consecutive chunk count on 64-bit `chunk_t`.
- `struct dm_exception_store_type` is the implementation vtable. It includes constructor/destructor, metadata read, exception prepare/commit, merge prepare/commit, snapshot drop, status, usage, and registry list node.
- `struct dm_exception_store` is an instance tying a type to a `dm_snapshot`, chunk sizing fields, private context, and userspace overflow capability.
- Inline helpers include `dm_chunk_number()`, consecutive-count accessors, `get_dev_size()`, and `sector_to_chunk()`.
- Declared APIs include type register/unregister, chunk-size setup, store create/destroy, global init/exit, and persistent/transient implementation init/exit.

## Control Flow

- This header is declarative, but it defines the expected snapshot lifecycle: create store, set chunk size, read existing metadata, prepare exceptions, commit exceptions, optionally merge exceptions, report status/usage, drop invalid snapshots, and destroy the store.
- The chunk helper flow masks physical chunk numbers from packed consecutive-count bits and adjusts the count with guarded increment/decrement helpers.
- Store implementations use `context` for implementation-private state while common snapshot code interacts only through `dm_exception_store_type`.

## Dependencies

- Linux block-device, hashed-list, and Device Mapper headers.
- Snapshot core provides `struct dm_snapshot` and the `dm_snap_origin()` / `dm_snap_cow()` accessors.
- The C implementation in `dm-exception-store.c` provides the registry and factory functions declared here.

## Integration Points

- Shared by snapshot core and by persistent/transient exception store implementations.
- The operation table is the main integration surface between generic snapshot target logic and concrete metadata layouts.
- `dm_exception_store_set_chunk_size()` and `sector_to_chunk()` define the common chunking model expected by all store implementations.

## Risks

- The packed consecutive-count format assumes 56 bits for chunk number and 8 bits for count; code that treats `new_chunk` as a plain device chunk without masking can misroute exceptions.
- Store operation callbacks can be asynchronous or metadata-heavy depending on implementation, so callers must honor callback contracts rather than assuming immediate persistence.
- Chunk size must remain a power of two and aligned to device block sizes; changing this contract affects all snapshot metadata implementations.

## Test/Build Signals

- Build signals include successful compilation of all snapshot exception store users against this vtable.
- API compatibility is tested indirectly by persistent and transient snapshot store registration and snapshot table construction.
- Behavioral signals include correct chunk conversion, consecutive exception merge accounting, snapshot usage reporting, and snapshot invalidation through `drop_snapshot()`.
