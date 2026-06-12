# Research: sources/linux/drivers/nvdimm/virtio_pmem.h

## Purpose
`virtio_pmem.h` defines shared state and function prototypes for the virtio persistent memory transport and flush implementation.

## Important APIs/Data Structures
- `struct virtio_pmem_request` combines a virtio pmem request, response, host-ack wait queue, buffer-available wait queue, and list node.
- `struct virtio_pmem` stores the virtio device, request virtqueue, flush mutex, NVDIMM bus descriptor, deferred request list, spinlock, and memory range.
- Prototypes export `virtio_pmem_host_ack()` and `async_pmem_flush()`.

## Control Flow
The header itself has no runtime flow, but its wait-queue/list fields model the lifecycle of a flush request: queued, submitted to virtqueue, host-acked, and woken.

## Dependencies
It depends on virtio-pmem UAPI structures, libnvdimm definitions, module infrastructure, mutexes, spinlocks, wait queues, and list handling through included kernel headers.

## Integration Points
`virtio_pmem.c` owns transport probe/remove and uses `struct virtio_pmem`. `nd_virtio.c` owns request submission and host acknowledgement using the same structures.

## Risks
The structure fields are shared across interrupt and process contexts, so locking expectations in implementation files must remain aligned. Any change to request layout must match `uapi/linux/virtio_pmem.h` host protocol semantics.

## Test/Build Signals
Build signals are direct: both virtio-pmem source files must include and agree on the definitions. Runtime signals are flush request completion, queue-full wakeups, and clean suspend/resume.
