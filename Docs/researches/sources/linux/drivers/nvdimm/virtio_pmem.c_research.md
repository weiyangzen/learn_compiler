# Research: sources/linux/drivers/nvdimm/virtio_pmem.c

## Purpose
`virtio_pmem.c` is the virtio transport driver that discovers a host-provided persistent-memory range and registers it with libnvdimm.

## Important APIs/Data Structures
- `virtio_pmem_probe()` initializes virtqueues, discovers the pmem range, registers an NVDIMM bus, and creates a pmem region.
- `virtio_pmem_validate()` validates shared-memory feature availability.
- `virtio_pmem_remove()`, `virtio_pmem_freeze()`, and `virtio_pmem_restore()` manage lifecycle and PM transitions.
- `id_table` matches `VIRTIO_ID_PMEM`; `features` advertises `VIRTIO_PMEM_F_SHMEM_REGION`.

## Control Flow
Probe checks config access, allocates `struct virtio_pmem`, initializes the flush virtqueue, reads range data either from a virtio shared-memory region or legacy config fields, registers an NVDIMM bus, builds an `nd_region_desc` with NUMA data, async flush callback, provider data, pagemap and async flags, marks the virtio device ready, and creates a pmem region. Failure paths reset the device, unregister the bus, and delete virtqueues.

## Dependencies
The driver depends on virtio core, virtqueue callback `virtio_pmem_host_ack()` from `nd_virtio.c`, libnvdimm bus/region APIs, NUMA physical-address helpers, and virtio pmem UAPI definitions.

## Integration Points
It installs `async_pmem_flush()` as the region flush hook. The resulting region is consumed by the normal NVDIMM region and pmem stack. Suspend/resume interacts with virtio freeze/restore by rebuilding the single flush virtqueue.

## Risks
The pmem region can become visible before the generic virtio probe marks the device ready, so this driver calls `virtio_device_ready()` early. Shared-memory feature validation clears the feature if the region cannot be queried. Resource lifetime is split between devm memory, virtqueue deletion, and NVDIMM bus unregister.

## Test/Build Signals
Signals include binding to virtio-pmem devices, successful shared-memory and legacy config discovery, NVDIMM bus/region creation, flush I/O through the virtqueue, and freeze/restore validation.
