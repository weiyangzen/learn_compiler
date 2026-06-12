# Research: sources/linux/include/linux/tee_core.h

## Purpose
Defines the internal API that the generic TEE subsystem provides to specific Trusted Execution Environment drivers.

## Important APIs/Data Structures
Core structures include `tee_device`, `tee_driver_ops`, `tee_desc`, `tee_shm_pool`, `tee_shm_pool_ops`, `tee_protmem_pool`, and `tee_protmem_pool_ops`. Shared-memory flags distinguish dynamic, user-mapped, pool, private, dma-buf, and DMA-allocated memory. Device APIs allocate/register/unregister TEE devices, manage users, attach sysfs groups, register DMA heaps, calculate client UUIDs, and manage shared memory IDs and references.

## Control Flow
A provider allocates a `tee_device` from a descriptor and ops table, registers it, opens contexts for users, creates sessions, invokes commands, registers memory, and unregisters the device after users drain. Pool ops back shared-memory allocation and protected-memory management.

## Dependencies
This header depends on cdev, device core, dma-buf, IDR, kref, scatter-gather, UUID, TEE UAPI, and public TEE driver definitions.

## Integration Points
OP-TEE or other TEE providers implement `tee_driver_ops`; generic character devices, dma-buf heaps, shared-memory pools, and client sessions interact through this API.

## Risks
Reference counts and unregister sequencing are subtle because contexts can outlive file descriptors. Shared-memory flags must reflect allocation provenance. Client UUID calculation can fail for credential-based logins.

## Test/Build Signals
Tests should cover device registration failure cleanup, open/close lifetime, shared-memory allocation/register/unregister, DMA heap teardown, session UUID calculation, and reference leaks.
