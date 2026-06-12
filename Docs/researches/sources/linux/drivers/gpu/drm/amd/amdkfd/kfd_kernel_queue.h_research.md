# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_kernel_queue.h

## Purpose
This header declares the KFD kernel queue interface and the in-memory state needed by the implementation. It provides the contract for reserving packet space, submitting queued packets, rolling back pending packet construction, and representing a kernel-owned queue.

## Important APIs/Data Structures
The declared APIs are `kq_acquire_packet_buffer`, `kq_submit_packet`, and `kq_rollback_packet`. `struct kernel_queue` stores the owning `kfd_node`, `mqd_manager`, backing `queue`, pending 32-bit and 64-bit write pointers, NOP packet value, memory objects for RPTR/WPTR/PQ/EOP/fence storage, GPU and CPU addresses for those allocations, and a `list_head` for manager-owned lists.

## Control Flow
The header itself has no executable control flow. Its comments define the expected call sequence: acquire a packet buffer with enough dwords, write the packet, submit to update WPTR and ring the doorbell, or rollback if packet construction fails. The implementation in `kfd_kernel_queue.c` maintains pending write state between acquisition and submission.

## Dependencies
It includes Linux list/types headers and `kfd_priv.h`, which supplies `struct kfd_node`, `struct mqd_manager`, `struct queue`, and `struct kfd_mem_obj` definitions. Users of this header must link against the kernel queue implementation and the surrounding KFD queue management code.

## Integration Points
Kernel queues are used by KFD queue-management paths that need driver-owned PM4/HIQ submission. The structure connects queue memory, MQD setup, doorbell signaling, and queue manager list ownership. The `mqd_mgr` field binds generic kernel-queue code to generation-specific MQD operations.

## Risks
The struct exposes raw CPU and GPU addresses and a union for 32-bit versus 64-bit write-pointer memory; incorrect interpretation can corrupt queue state. Callers must respect the acquire/submit/rollback protocol, because direct writes to `pending_wptr` or backing memory bypass ring-space checks. The header declares packet APIs but not `kernel_queue_init` or `kernel_queue_uninit`, so those may be visible through other project-local declarations.

## Test/Build Signals
Build coverage should catch mismatches with `kfd_kernel_queue.c` and with definitions from `kfd_priv.h`. Runtime validation comes from kernel queue tests or workloads that exercise packet reservation, submission, rollback, and teardown across 32-bit and 64-bit doorbell devices.
