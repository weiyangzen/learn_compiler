# Research: sources/linux/drivers/tee/amdtee/amdtee_private.h

## Purpose
`amdtee_private.h` defines the private driver contract for the AMD-TEE Linux driver. It centralizes driver constants, GlobalPlatform-style return codes, session/shared-memory bookkeeping types, session ID packing helpers, and prototypes for the core, call, and shared-memory pool implementation files.

## Important APIs/Data Structures
Key structures are `struct amdtee`, `struct amdtee_session`, `struct amdtee_context_data`, `struct amdtee_shm_data`, `struct amdtee_ta_data`, and `struct shmem_desc`. `amdtee_session` tracks a loaded TA handle, per-TA session info slots, a bitmap of used session indexes, a kref, and a spinlock. `amdtee_context_data` owns per-context session and shared-memory lists. Inline helpers `set_session_id()`, `get_ta_handle()`, and `get_session_index()` encode a session as upper 16-bit index plus lower 16-bit TA handle.

## Control Flow
This header has no runtime control flow, but it defines the cross-file call graph: TEE core operations call `amdtee_open_session()`, `amdtee_close_session()`, `amdtee_invoke_func()`, and shared-memory map/unmap helpers; those call lower-level `handle_*` PSP command wrappers in `call.c`.

## Dependencies
It depends on the TEE core API, Linux list/kref/mutex/spinlock/types helpers, and `amdtee_if.h` for PSP command structures and AMD TEE operation constants.

## Integration Points
`core.c`, `call.c`, and `shm_pool.c` include this header. It also forms the internal bridge from the generic `/dev/tee*` driver callbacks to AMD PSP firmware commands.

## Risks
The packed session ID scheme assumes TA handles fit meaningfully in the lower 16 bits and session indexes fit in 16 bits. Changes to session list locking, `TEE_NUM_SESSIONS`, or shared-memory data ownership can create leaks, stale buffer IDs, or invalid TA references across the core and command wrapper files.

## Test/Build Signals
Build signals are type/prototype agreement among AMD-TEE objects and availability of `amdtee_if.h`. Runtime signals are correct session ID decode/encode, session list cleanup on context release, and stable buffer ID lookup during memref conversion.
