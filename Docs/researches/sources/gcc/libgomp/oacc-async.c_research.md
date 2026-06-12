# Research: sources/gcc/libgomp/oacc-async.c

## Purpose
Implements OpenACC asynchronous queue management and wait/test APIs for libgomp. It translates OpenACC async identifiers into per-device queue objects, dispatches synchronization requests to plugin hooks, and manages queue lifetime for each attached device.

## Important APIs/Data Structures
- `lookup_goacc_asyncqueue` / `get_goacc_asyncqueue`: core mapping from OpenACC async IDs to `struct goacc_asyncqueue *`.
- `acc_async_test`, `acc_async_test_all`, `acc_wait`, `acc_wait_async`, `acc_wait_all`, `acc_wait_all_async`: user-visible OpenACC async control functions.
- `GOACC_wait` / `goacc_wait`: ABI and helper for `wait` clauses with explicit wait lists.
- `goacc_init_asyncqueues`, `goacc_fini_asyncqueues`, `goacc_async_free`: device lifecycle support for async queue arrays and callback-based deferred frees.
- `struct gomp_device_descr::openacc.async`: owns `nasyncqueue`, indexed queue array, active linked list, function pointers, and a mutex.
- `struct goacc_thread`: supplies the current device binding needed to access queues.

## Control Flow
- `validate_async_val` normalizes API values: `acc_async_sync` maps to no queue, `acc_async_noval` maps to slot 0, nonnegative IDs are shifted by one.
- `lookup_goacc_asyncqueue` optionally grows the device queue array, lazily constructs queues with `construct_func`, and links new queues into the active list under the device async lock.
- Test/wait APIs fetch the current thread/device, optionally look up a queue without creating it, then dispatch to plugin hooks such as `test_func`, `synchronize_func`, or `serialize_func`.
- `acc_wait_async` and `acc_wait_all_async` either serialize work into a destination async queue or fall back to synchronous waits when no destination queue exists.
- `GOACC_wait` handles clause-driven waits: initialize runtime if needed, set up profiling state, then either iterate explicit wait IDs through `goacc_wait` or interpret empty wait-lists as `wait all`.
- Finalization walks the active queue list, calls `destruct_func` on each queue, frees the queue table, and destroys the async mutex.

## Dependencies
- `openacc.h` for async constants and public API declarations.
- `oacc-int.h` for thread accessors, profiling helpers, and async helper prototypes.
- `libgomp.h` for fatal/error handling, memory allocation, mutexes, and device descriptors.
- Device plugin callbacks in `gomp_device_descr->openacc.async`.

## Integration Points
- Called from memory movement and parallel-launch code whenever an OpenACC clause carries `async(...)` or `wait(...)`.
- Device initialization/finalization code must call `goacc_init_asyncqueues` and `goacc_fini_asyncqueues` so queue state exists before use and is cleaned after shutdown.
- Profiling hooks wrap most public APIs through `GOACC_PROFILING_SETUP_P`, so async actions surface in the OpenACC profiling interface.

## Risks
- Async ID normalization reserves queue slot 0 for `acc_async_noval`; any future change in default-async semantics would ripple through queue indexing.
- Several comments note unresolved semantics for `acc_async_sync` cases and local-thread synchronization, so behavior there is partly policy-driven rather than fully settled.
- Queue creation and destruction occur under device-level async locking; plugin hooks must not violate those locking assumptions.
- `acc_wait_all` uses `goacc_thread()` rather than the stricter `get_goacc_thread()` helper, so malformed caller state could produce a null dereference path if invariants are broken elsewhere.

## Test/Build Signals
- Uses strong aliases for legacy compatibility names when supported.
- Behavior depends heavily on plugin-supplied async hooks; host and accelerator plugins should both be exercised.
- Fatal error paths cover invalid async IDs, queue creation failure, and failed synchronization/serialization operations.
