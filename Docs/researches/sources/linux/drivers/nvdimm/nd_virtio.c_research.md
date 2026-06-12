# Research: sources/linux/drivers/nvdimm/nd_virtio.c

## Purpose
`nd_virtio.c` implements the host-ack and flush submission side of virtio persistent memory. It provides the asynchronous flush callback that libnvdimm regions can use to persist pmem writes through a virtqueue-backed host command.

## Important APIs/Data Structures
- `virtio_pmem_host_ack()` is the virtqueue callback exported for the virtio-pmem transport.
- `async_pmem_flush()` is exported as the `nd_region_desc.flush` callback for virtio pmem regions.
- `virtio_pmem_flush()` sends a `VIRTIO_PMEM_REQ_TYPE_FLUSH` request and waits for a response.
- `struct virtio_pmem_request` carries request/response buffers, wait queues, completion state, and a list node for deferred submissions.

## Control Flow
Flush submission serializes on `flush_lock`, checks whether the virtio device needs reset, allocates a request, builds request/response scatterlists, and tries `virtqueue_add_sgs()`. If the virtqueue is full, the request is queued on `req_list` and waits for `virtio_pmem_host_ack()` to mark a buffer available. After a successful kick, it waits for host acknowledgement and returns the host status. `async_pmem_flush()` either submits a chained child bio for asynchronous flush context or directly calls the virtio flush helper.

## Dependencies
This file depends on the structures from `virtio_pmem.h`, virtqueue APIs, wait queues, spinlocks, mutexes, block bio chaining, and libnvdimm `struct nd_region`.

## Integration Points
`virtio_pmem.c` installs `async_pmem_flush` into the NVDIMM region descriptor and sets `provider_data` to the virtio device. The pmem block driver calls `nvdimm_flush()`, which reaches this file through `nd_region->flush`.

## Risks
The virtqueue wait path must not lose wakeups when descriptors become available. Serialization means flush throughput is limited to one outstanding flush per device. Error handling intentionally collapses many virtqueue failures to `-EIO`, so diagnosing host/device faults may require virtio logs.

## Test/Build Signals
Build signals include successful linkage with `virtio_pmem.c` exports. Runtime validation requires virtio-pmem devices, write+flush I/O, full-virtqueue stress, suspend/reset cases that set `VIRTIO_CONFIG_S_NEEDS_RESET`, and bio flush completion checks.
