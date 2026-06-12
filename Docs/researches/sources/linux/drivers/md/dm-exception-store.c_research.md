# Research: sources/linux/drivers/md/dm-exception-store.c

## Purpose

`dm-exception-store.c` implements the registry and factory for Device Mapper snapshot exception store implementations. It lets persistent and transient snapshot stores register a `dm_exception_store_type`, resolves requested store types, validates chunk size, constructs stores for snapshot targets, and releases type module references on destroy.

## Important APIs/Data Structures

- `_exception_store_types` is the global list of registered `dm_exception_store_type` objects, protected by `_lock`.
- `__find_exception_store_type()`, `_get_exception_store_type()`, `get_type()`, and `put_type()` implement lookup, module reference acquisition, module autoload, and release.
- Exported APIs are `dm_exception_store_type_register()`, `dm_exception_store_type_unregister()`, `dm_exception_store_set_chunk_size()`, `dm_exception_store_create()`, and `dm_exception_store_destroy()`.
- Initialization APIs `dm_exception_store_init()` and `dm_exception_store_exit()` register/unregister transient and persistent store implementations.

## Control Flow

- Store implementations call `dm_exception_store_type_register()` to add their type name to the registry. Duplicate names fail with `-EBUSY`.
- `dm_exception_store_create()` expects at least a persistence selector and chunk size. It accepts `P...` for persistent and `N...` for transient stores, looks up the type, attaches the snapshot pointer, parses chunk size, and invokes the selected type constructor.
- `get_type()` first tries an already registered type. If missing, it requests modules named `dm-exstore-<type_name>`, truncating the name at the last dash on repeated attempts.
- `dm_exception_store_set_chunk_size()` requires a power-of-two chunk size, alignment to both COW and origin logical block sizes, and a size that fits the internal sector arithmetic.
- `dm_exception_store_destroy()` calls the concrete store destructor, drops the module reference, and frees the wrapper.
- `dm_exception_store_init()` registers transient first, then persistent; failure of persistent registration unwinds transient registration.

## Dependencies

- The local contract is defined in `dm-exception-store.h`.
- Device Mapper snapshot code supplies `dm_snapshot`, `dm_snap_cow()`, and `dm_snap_origin()`.
- Linux module loading and reference counting, spinlocks, list APIs, string helpers, and block logical block-size APIs.
- Concrete implementations are initialized by `dm_transient_snapshot_init()` and `dm_persistent_snapshot_init()`.

## Integration Points

- Snapshot targets call `dm_exception_store_create()` during table construction and use the returned store operations for metadata reads, exception allocation, merge, usage, and status.
- Exception store modules integrate by registering a `dm_exception_store_type` with a unique short name and function table.
- Autoload naming convention is part of the integration contract: `dm-exstore-<type>`.

## Risks

- Registry lookup and module references are guarded by a spinlock. Any change that calls sleeping code while holding `_lock` would be unsafe.
- Chunk size validation uses origin and COW logical block sizes through snapshot accessors; invalid snapshot device state can make construction fail.
- The create path passes any characters after the initial `P` or `N` selector as constructor options. Store-specific parsers must handle that string carefully.
- Failure unwinding must call `put_type()` only after a type reference was acquired.

## Test/Build Signals

- Build signals include exported symbols resolving for snapshot code and successful init/exit registration of transient and persistent stores.
- Unit-level tests should cover duplicate registration, unregister of missing types, module lookup failure, invalid selector, invalid chunk sizes, and constructor failure unwind.
- Runtime signals are snapshot table load success, snapshot status/usage working through the store operations, and clean module unload after all stores are destroyed.
