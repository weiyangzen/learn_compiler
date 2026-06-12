# Research: sources/gcc/libgomp/oacc-init.c

## Purpose
Owns OpenACC runtime initialization, device registration/selection, per-thread attachment, and shutdown. This is the central state manager that bridges global device discovery with thread-local `goacc_thread` bindings.

## Important APIs/Data Structures
- Global state: `acc_device_lock`, `acc_init_state_lock`, `cached_base_dev`, `dispatchers[_ACC_device_hwm]`, TLS keys/data, `goacc_threads`.
- `goacc_register`: registers a base `gomp_device_descr` per device type.
- `resolve_device`: converts `acc_device_t` requests into a concrete base device descriptor.
- `acc_init`, `acc_shutdown`, `acc_get_num_devices`, `acc_set_device_type`, `acc_get_device_type`, `acc_get_device_num`, `acc_set_device_num`, `acc_get_property`, `acc_get_property_string`, `acc_on_device`.
- Thread lifecycle helpers: `goacc_new_thread`, `goacc_destroy_thread`, `goacc_attach_host_thread_to_device`.
- Runtime lifecycle helpers: `goacc_runtime_initialize`, `goacc_runtime_deinitialize`, `goacc_lazy_initialize`, `goacc_save_and_set_bind`, `goacc_restore_bind`.
- `struct goacc_thread`: per-thread binding, mapped-data stack, profiling context, and target TLS pointer.

## Control Flow
- Runtime initialization sets up locks/TLS and registers the host backend through `goacc_host_init`.
- Device plugins register base devices via `goacc_register`; only target ID 0 is stored in `dispatchers`, with sibling instances assumed contiguous in memory.
- `resolve_device` implements OpenACC device selection semantics: explicit types, default-device environment selection (`goacc_device_type`), first non-host fallback, then host fallback if needed.
- `acc_init_1` marks initialization state, emits profiling events, resolves the selected device instance, initializes it with `gomp_init_device`, and only then marks the state as initialized to avoid profiling-related deadlocks.
- `goacc_attach_host_thread_to_device` creates a `goacc_thread` if needed, chooses a base device, stores thread-local bindings, resets per-thread OpenACC state, and allocates plugin-specific TLS with `create_thread_data_func`.
- `acc_shutdown_1` unloads images, tears down per-thread TLS and mappings, finalizes initialized devices, and errors out on unsafe states like shutdown during an active `acc data` region.
- `goacc_lazy_initialize` is the implicit entry path used by most OpenACC APIs: initialize targets once, select a default device if none is cached, then attach the current host thread.

## Dependencies
- `libgomp.h` for devices, target initialization/finalization, mutexes, fatal/error helpers, and environment globals like `goacc_device_num`.
- `oacc-int.h` and `openacc.h` for type declarations and internal helpers.
- `pthread` TLS APIs when compiler TLS is unavailable.
- Profiling helpers from `oacc-profiling.c`.

## Integration Points
- Every OpenACC API that needs a device eventually depends on `goacc_lazy_initialize` or explicit `acc_init`.
- The host backend is registered here, and accelerator plugins rely on `goacc_register`.
- Memory, async, parallel, and profiling subsystems all consume `goacc_thread` state created in this file.
- `acc_get_property*` delegates to the active device's `openacc.get_property_func`.

## Risks
- Lock ordering is delicate: `acc_device_lock`, per-device locks, thread-list lock, and profiling lock interact, with explicit deadlock avoidance around initialization profiling.
- `dispatchers` stores only base devices and assumes sibling instances are contiguous; plugin/device layout changes would break indexing.
- Shutdown is intentionally strict and fatal for active mapped-data regions or host-fallback binds, so misordered caller behavior crashes the program.
- TLS cleanup depends on per-thread destructor execution or explicit thread teardown; leaks are possible if threads terminate abnormally.

## Test/Build Signals
- Contains both compiler-TLS and pthread-key implementations, so platform coverage matters.
- `goacc_runtime_deinitialize` is a destructor, which affects process-exit behavior.
- Profiling-aware initialization and shutdown paths should be tested with and without profiling enabled.
