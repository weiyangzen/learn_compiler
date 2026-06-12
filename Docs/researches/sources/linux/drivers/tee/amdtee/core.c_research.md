# Research: sources/linux/drivers/tee/amdtee/core.c

## Purpose
`core.c` registers the AMD-TEE driver with the Linux TEE subsystem and implements client context, session, firmware loading, shared-memory tracking, and generic TEE operation callbacks.

## Important APIs/Data Structures
The main objects are the global `drv_data`, `struct amdtee`, per-context `struct amdtee_context_data`, per-TA `struct amdtee_session`, and per-buffer `struct amdtee_shm_data`. The TEE driver surface is `amdtee_ops` and `amdtee_desc`, with callbacks for version, open, release, open/close session, invoke, and cancel. `copy_ta_binary()` maps a TA UUID to `/amdtee/<uuid>.bin` firmware.

## Control Flow
Module init checks PSP TEE availability, allocates driver state, creates the AMD shared-memory pool, allocates a TEE client device, and registers it. Opening a TEE context allocates session and SHM lists. Opening a session loads the TA firmware, allocates or reuses a TA session object, opens the secure session, stores secure `session_info` in the first free bitmap slot, and rewrites the public session ID. Closing validates the packed ID, clears the slot, closes the secure session, unloads the TA, and drops the kref. Release closes all remaining sessions and frees context state. Shared-memory map/unmap maintain a context-local kaddr-to-buffer-ID list around PSP map/unmap commands.

## Dependencies
It depends on Linux firmware loading, the TEE core device API, PSP TEE status checks, `amdtee_config_shm()`, command wrappers in `call.c`, kernel page allocation for copied TA images, and list/mutex/spinlock/kref helpers.

## Integration Points
The module exports one `amdtee-clnt` TEE device to userspace and uses the AMD PSP firmware interface underneath. The shared-memory pool in `shm_pool.c` calls back into `amdtee_map_shmem()`/`amdtee_unmap_shmem()`, and parameter conversion in `call.c` uses `get_buffer_id()`.

## Risks
The firmware path is constructed from the user-requested UUID and must stay within `TA_PATH_MAX`. Failure paths rely on `arg->ret` as well as kernel return codes. Session destruction unlocks `session_list_mutex` inside the kref callback via `kref_put_mutex()`, making locking semantics easy to break. Module exit unregisters the device and pool but does not explicitly free the top-level `amdtee`/`drv_data` allocations.

## Test/Build Signals
Build requires PSP TEE support and firmware APIs. Runtime signals include successful `psp_check_tee_status()`, `/dev/tee*` registration with implementation ID `TEE_IMPL_ID_AMDTEE`, firmware request paths for TA UUIDs, session open/close stress with 32-slot limits, shared-memory map/unmap list cleanup, and graceful release of contexts with open sessions.
