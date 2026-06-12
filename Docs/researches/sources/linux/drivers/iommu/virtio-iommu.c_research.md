# Research: sources/linux/drivers/iommu/virtio-iommu.c

## Purpose
This file implements the virtio-IOMMU driver. It bridges Linux IOMMU domains to a virtio device by sending attach, detach, map, unmap, probe, and fault/event requests over virtqueues.

## Important APIs/data structures
Primary state is `struct viommu_dev`, `struct viommu_domain`, `struct viommu_endpoint`, `struct viommu_mapping`, `struct viommu_request`, and `struct viommu_event`. Important operations include `viommu_send_req_sync()`, `viommu_send_attach_req()`, `viommu_probe_endpoint()`, `viommu_domain_alloc_paging()`, `viommu_attach_dev()`, `viommu_map_pages()`, `viommu_unmap_pages()`, `viommu_iova_to_phys()`, `viommu_probe_device()`, `viommu_release_device()`, and `viommu_probe()`/`viommu_remove()` for virtio lifecycle. The driver registers `viommu_ops` with the IOMMU core and `virtio_iommu_drv` with virtio.

## Control flow
Virtio probe validates features, reads config ranges, creates request and event virtqueues, registers an IOMMU device, and fills the event queue. Endpoint probing sends a device probe request, caches endpoint properties and reserved regions, and connects devices to the virtio IOMMU instance. Attaching a device sends an attach request and replays existing mappings. Mapping records an interval-tree mapping and sends a map request; unmapping sends an unmap request and removes recorded intervals. Event callbacks pull fault buffers from the event queue, report IOMMU faults, and recycle buffers.

## Dependencies
The file uses virtio core/config APIs, `uapi/linux/virtio_iommu.h`, Linux IOMMU core, DMA-IOMMU helpers, interval trees, PCI/OF discovery, wait queues, and freezer-aware request waiting.

## Integration points
The driver integrates with virtio IDs through `VIRTIO_ID_IOMMU`, with firmware through OF/fwnode matching, with generic IOMMU groups via `generic_device_group()`, with reserved-memory reporting through `iommu_resv_region`, and with DMA API setup through IOMMU core domain attachment.

## Risks
Request queue synchronization and event-buffer lifetime are central risks. Map/unmap state can diverge if interval-tree updates and virtio requests fail in different phases. Identity-domain handling, reserved MSI windows, and feature negotiation must match the device implementation exactly. Fault reporting depends on correct event status validation.

## Test/build signals
Build needs virtio, IOMMU, DMA-IOMMU, OF or PCI discovery, and the virtio IOMMU UAPI header. Runtime signals include virtio feature negotiation, successful virtqueue creation, endpoint probe results, stable DMA mapping under attached devices, and fault events routed to the IOMMU fault path without queue starvation.
