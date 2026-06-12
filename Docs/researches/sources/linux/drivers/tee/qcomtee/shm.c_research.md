# Research: sources/linux/drivers/tee/qcomtee/shm.c

## Purpose

This file implements QCOMTEE shared-memory allocation for transport messages and the QCOMTEE TEE shared-memory pool. It sizes inbound/outbound message buffers, allocates them from the TEE pool, zeroes them for QTEE, and bridges dynamically allocated shared memory into Qualcomm secure world.

## Important APIs/data structures

- `MAX_OUTBOUND_BUFFER_SIZE` caps callback/asynchronous outbound message space at 4 KiB.
- `MAX_INBOUND_BUFFER_SIZE` caps direct invocation message space at 4 MiB.
- `qcomtee_msg_buffers_alloc()` allocates and maps per-invocation inbound/outbound `tee_shm` buffers.
- `qcomtee_msg_buffers_free()` releases those buffers.
- `qcomtee_shm_register()` and `qcomtee_shm_unregister()` create/delete Qualcomm TZ memory shared-memory bridges.
- `qcomtee_shm_pool_alloc()` creates a `tee_shm_pool` with dynamic allocation operations.

## Control flow

`qcomtee_msg_buffers_alloc()` starts with the marshaled message header size, adds aligned sizes for all input and output buffers, validates against the inbound cap, allocates a private inbound buffer, allocates a fixed outbound buffer, resolves virtual addresses through `tee_shm_get_va()`, records buffer sizes, and zeroes both buffers. The pool allocation callback delegates to `tee_dyn_shm_alloc_helper()`, which calls `qcomtee_shm_register()` to create the secure-world bridge. Freeing delegates to `tee_dyn_shm_free_helper()` and deletes the bridge.

## Dependencies

The file depends on generic TEE shared-memory helpers, QCOMTEE message offset/alignment helpers, and Qualcomm TZ memory bridge APIs (`qcom_tzmem_shm_bridge_create()` and `qcom_tzmem_shm_bridge_delete()`).

## Integration points

`core.c` calls `qcomtee_msg_buffers_alloc()` before marshaling any object invocation and `qcomtee_msg_buffers_free()` afterward. `call.c` creates the pool during probe via `qcomtee_shm_pool_alloc()` and passes it to `tee_device_alloc()`. The generic TEE memory code calls the pool ops for QCOMTEE private and user shared-memory allocations.

## Risks

Buffer sizing must use overflow-safe helpers and exact QTEE alignment rules; an undersized buffer would corrupt marshaled payloads. `tee_shm_get_va()` returns error pointers, but this file assumes success after allocation. The outbound buffer is fixed at 4 KiB, so large callback or async payloads are unsupported. Secure bridge failures surface as allocation failures and will prevent invocation.

## Test/build signals

Build coverage requires QCOMTEE and Qualcomm TZ memory support. Runtime tests should cover small and near-limit input/output buffers, private transport allocation/free, secure bridge create/delete, and malformed requests exceeding 4 MiB. Memory debugging should show no leaked `tee_shm` objects after failed second-buffer allocation or invocation cleanup.
