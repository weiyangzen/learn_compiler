# Research: sources/linux/drivers/tee/tstee/core.c

## Purpose

This file implements the Arm Trusted Services TEE driver over FF-A. It exposes Trusted Services Secure Partitions through the generic Linux TEE ABI, maps TEE sessions to Trusted Services interface IDs, invokes service operations with FF-A direct messages, and shares/unshares TEE shared memory through FF-A memory operations.

## Important APIs/data structures

- `struct tstee` stores the FF-A device, TEE device, and shared-memory pool.
- `struct ts_session` stores the Trusted Services interface ID for one TEE session.
- `struct ts_context_data` stores per-context sessions in an xarray.
- `tstee_get_version()`, `tstee_open()`, `tstee_release()`, `tstee_open_session()`, `tstee_close_session()`, and `tstee_invoke_func()` implement TEE driver ops.
- `tstee_shm_register()` and `tstee_shm_unregister()` implement FF-A memory share/relinquish/reclaim.
- `tstee_probe()` checks protocol compatibility, creates the pool, allocates a TEE device, and registers it.

## Control flow

Probe forces 32-bit FF-A direct messaging, verifies the Trusted Services RPC protocol version, allocates driver state, creates a dynamic SHM pool, allocates/registers a generic TEE device, and stores driver data on the FF-A device. Opening a TEE context initializes a session xarray. Opening a session sends `TS_RPC_OP_SERVICE_INFO` with the requested UUID, receives an interface ID, allocates `ts_session`, and returns an xarray index as the TEE session ID.

Invocation loads the session under xarray lock, extracts opcode and a shared-memory ID/length from parameter 0, optionally resolves the SHM and uses its FF-A memory handle, then sends a service direct request. It returns the service status in `arg->ret` and response length through parameter 0 when valid. Shared-memory registration shares pages with the secure partition, then sends `TS_RPC_OP_RETRIEVE_MEM`; unregister sends `TS_RPC_OP_RELINQ_MEM` and reclaims the FF-A handle.

## Dependencies

The file depends on `linux/arm_ffa.h`, generic TEE core APIs, dynamic TEE SHM helpers, xarray, scatterlist construction from pages, and the protocol constants in `tstee_private.h`.

## Integration points

The FF-A bus matches the Trusted Services RPC protocol UUID and calls this driver's probe/remove. The generic TEE core calls `tstee_ops` for userspace TEE sessions and invokes. `tee_shm.c` calls the pool ops, which call the TSTEE FF-A memory registration hooks.

## Risks

The invoke ABI assumes parameter 0 contains a value pair with SHM ID and request length; malformed or missing parameters are not deeply validated here. Session lookup copies the interface ID while holding the lock but does not hold a reference to the session object after unlock; concurrent close during invoke should be reviewed for race safety, even though only the copied ID is used. Memory sharing must reclaim FF-A handles on all retrieve failures to avoid secure-world leaks.

## Test/build signals

Build with `CONFIG_ARM_TSTEE` and FF-A transport enabled. Runtime signals include successful FF-A match on `TS_RPC_UUID`, protocol version check success, TEE device registration with `TEE_IMPL_ID_TSTEE`, session open for a known service UUID, invoke with and without shared memory, and memory share/relinquish/reclaim on SHM allocation/free. Negative tests should cover unsupported protocol version, unknown service UUID, invalid SHM ID, request length exceeding SHM size, and failed retrieve/relinquish statuses.
