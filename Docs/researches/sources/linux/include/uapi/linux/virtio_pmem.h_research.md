# Research: sources/linux/include/uapi/linux/virtio_pmem.h

## Purpose
Defines the virtio persistent memory ABI, including configuration for a persistent memory aperture and the request/response format for flush operations.

## Important APIs/data structures
The header exports `VIRTIO_PMEM_F_SHMEM_REGION`, `VIRTIO_PMEM_SHMEM_REGION_ID`, `struct virtio_pmem_config`, `VIRTIO_PMEM_REQ_TYPE_FLUSH`, `struct virtio_pmem_req`, and `struct virtio_pmem_resp`.

## Control flow
A driver discovers the persistent memory region through config or shared-memory feature negotiation, exposes it to the memory subsystem, and submits flush requests when persistence ordering is required. The device replies with a return code in the response.

## Dependencies
It includes `linux/types.h`, `linux/virtio_ids.h`, and `linux/virtio_config.h`.

## Integration points
Integrates with nvdimm/pmem plumbing, DAX-style mappings, virtio transports, and hypervisor-backed persistent memory devices.

## Risks
Flush completion semantics are the central correctness risk; acknowledging too early can lose durability. Region size/start fields and shared-memory IDs must match transport discovery.

## Test/build signals
Runtime signals include persistent memory namespace discovery, DAX or block-mode access, flush/fsync durability tests, and migration or reboot persistence checks.
