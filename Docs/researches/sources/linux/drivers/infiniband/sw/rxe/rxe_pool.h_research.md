# Research: sources/linux/drivers/infiniband/sw/rxe/rxe_pool.h

## Purpose
`rxe_pool.h` declares the shared object pool abstraction used by RXE verbs objects. It provides a uniform embedded `rxe_pool_elem`, pool metadata, and convenience macros for reference and cleanup operations.

## Important APIs/Data Structures
- `enum rxe_elem_type` lists all pool-managed RXE object types.
- `struct rxe_pool_elem` embeds pool pointer, object pointer, `kref`, list node, completion, and index.
- `struct rxe_pool` stores object limits, xarray state, cleanup callback, and allocation cursor.
- Macros such as `rxe_add_to_pool()`, `rxe_get()`, `rxe_put()`, `rxe_cleanup()`, `rxe_read()`, and `rxe_finalize()` wrap the internal functions.

## Control Flow
Object-specific create paths add an object to a typed pool, initialize object fields, then finalize to publish the index. Users that find or hold objects call `rxe_get()`/`rxe_put()`. Destroy paths call `rxe_cleanup()` to remove the index and wait for references to drain.

## Dependencies
The declarations require kernel `kref`, completions, xarray, and RXE forward declarations supplied through include order. The implementation lives in `rxe_pool.c`.

## Integration Points
Every core RXE object in `rxe_verbs.h` embeds an `rxe_pool_elem`. QP receive lookup, AH numbers, SRQ numbers, memory keys, and object destruction all depend on this header's contract.

## Risks
Because macros assume a field named `elem`, new pool-managed objects must match that layout. Callers must not expose partially initialized objects before `rxe_finalize()`. Reference leaks delay cleanup and can produce timeout warnings.

## Test/Build Signals
Build verifies object layout and macro usage. Runtime signals include successful object index allocation, lookup by index, reference count changes, and clean pool teardown without non-empty xarray warnings.
