# Research: sources/linux/include/uapi/linux/virtio_iommu.h

## Purpose
Defines the virtio IOMMU device protocol, including device configuration, domain attach/detach, map/unmap, probe properties, and fault reporting. It is the shared ABI between a guest IOMMU driver and a virtio IOMMU device.

## Important APIs/data structures
Feature bits include input/domain ranges, map/unmap, bypass, probe, MMIO, and bypass config. `struct virtio_iommu_config` exposes page size and range limits. Request structures include `virtio_iommu_req_attach`, `detach`, `map`, `unmap`, and `probe`; `struct virtio_iommu_fault` reports translation failures.

## Control flow
A driver negotiates features, reads config limits, attaches endpoints to domains, maps IOVA ranges to physical ranges with read/write/MMIO flags, unmaps ranges, probes endpoint properties, and handles fault queue entries.

## Dependencies
It includes `linux/types.h` and uses explicit little-endian integer types for wire-visible fields.

## Integration points
Integrates with virtio transport discovery, guest DMA/IOMMU subsystems, and hypervisor or vhost device models that enforce mappings for assigned or emulated devices.

## Risks
Off-by-one range handling and page-size mismatches can corrupt DMA isolation. Variable-length probe properties require strict alignment and tail parsing. Bypass support is security-sensitive.

## Test/build signals
Build signals include UAPI compile coverage. Runtime tests should cover attach/detach, map/unmap permissions, reserved memory probe parsing, bypass negotiation, and fault generation for invalid accesses.
