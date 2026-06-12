# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_kernel_queue.c

## Purpose
This file implements KFD kernel queues used by the driver to submit PM4/HIQ packets to GPU hardware. It owns queue memory allocation, MQD setup, packet-buffer reservation, write-pointer updates, doorbell ringing, rollback, and teardown.

## Important APIs/Data Structures
Public APIs are `kernel_queue_init`, `kernel_queue_uninit`, `kq_acquire_packet_buffer`, `kq_submit_packet`, and `kq_rollback_packet`. Internal helpers are `kq_initialize` and `kq_uninitialize`. The main data structure is `struct kernel_queue`, defined in the header, which tracks PQ, RPTR, WPTR, EOP memory, MQD manager, queue object, pending write pointers, doorbell, and NOP packet encoding.

## Control Flow
Initialization obtains a kernel doorbell, allocates GTT sub-allocations for the packet queue, EOP memory on post-CIK ASICs, read pointer, and write pointer, initializes queue properties, creates a `struct queue`, allocates and initializes an HIQ MQD, and loads the HIQ into a fixed pipe/queue when requested. Teardown destroys the HIQ MQD when possible under the reset-domain read lock, frees MQD and GTT allocations, releases the doorbell, and uninitializes the queue. Packet acquisition calculates free ring space from hardware read pointer and pending write pointer, wraps by filling the tail with NOP packets, and advances pending pointers. Submission checks fatal error state, orders packet writes with memory barriers, writes 32-bit or 64-bit WPTR memory, and rings the matching doorbell. Rollback resets pending pointers to the committed WPTR.

## Dependencies
The file depends on KFD queue and DQM helpers, PM4 headers/opcodes, GTT sub-allocation, doorbell accessors, MQD manager operations, and `amdgpu_amdkfd_is_fed`. It also uses the amdgpu reset domain semaphore for HIQ destruction.

## Integration Points
KFD DQM and HIQ command paths create kernel queues through `kernel_queue_init`. MQD generation-specific managers provide allocate/init/load/destroy/free operations. Hardware consumption is coordinated through RPTR/WPTR memory and doorbell writes.

## Risks
Ring-buffer arithmetic must reserve one dword to distinguish full from empty; off-by-one errors can overwrite unread packets. The wrap path fills NOPs and advances 64-bit WPTR, so 32/64-bit pointer consistency is critical. If `amdgpu_amdkfd_is_fed` returns true, packets are not submitted. HIQ destruction is skipped if reset-domain locking fails, which avoids reset deadlock but can leave hardware cleanup to broader teardown.

## Test/Build Signals
Tests should cover queue creation/teardown, packet acquisition with wraparound, rollback after failed packet construction, 32-bit and 64-bit doorbell devices, and failure unwinding for each allocation stage. Runtime signals include successful HIQ load, no ring corruption under repeated submissions, and clean behavior during GPU fatal-error/reset paths.
