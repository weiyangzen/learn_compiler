# Research: sources/linux/include/uapi/linux/vfio.h

## Purpose

`vfio.h` defines the public userspace ABI for VFIO: the container, group, device, IOMMU, interrupt, DMA mapping, device feature, migration, and architecture-specific ioctl contracts used by virtual machine monitors and device-management tools. It is a UAPI header, so its central purpose is stable binary layout rather than executable logic.

## Important APIs/Data Structures

- Global API/version and extension IDs: `VFIO_API_VERSION`, `VFIO_GET_API_VERSION`, `VFIO_CHECK_EXTENSION`, `VFIO_SET_IOMMU`, and extension constants such as `VFIO_TYPE1_IOMMU`, `VFIO_SPAPR_TCE_IOMMU`, `VFIO_NOIOMMU_IOMMU`, `VFIO_UNMAP_ALL`, and `VFIO_UPDATE_VADDR`.
- Capability chain ABI: `struct vfio_info_cap_header` provides `id`, `version`, and `next` offsets for extensible INFO ioctl payloads.
- Group ABI: `struct vfio_group_status` plus `VFIO_GROUP_GET_STATUS`, `VFIO_GROUP_SET_CONTAINER`, `VFIO_GROUP_UNSET_CONTAINER`, and `VFIO_GROUP_GET_DEVICE_FD`.
- Device discovery and region/IRQ ABI: `struct vfio_device_info`, `struct vfio_region_info`, `struct vfio_irq_info`, `struct vfio_irq_set`, and ioctls including `VFIO_DEVICE_GET_INFO`, `VFIO_DEVICE_GET_REGION_INFO`, `VFIO_DEVICE_GET_IRQ_INFO`, `VFIO_DEVICE_SET_IRQS`, and `VFIO_DEVICE_RESET`.
- PCI, CCW, AP fixed indexes: enums for PCI BAR/ROM/config/VGA regions and interrupt groups, CCW config/IRQ indexes, and AP request/config-change IRQ indexes.
- PCI hot reset and graphics helpers: `struct vfio_pci_hot_reset_info`, `struct vfio_pci_hot_reset`, `struct vfio_device_gfx_plane_info`, and `struct vfio_device_ioeventfd`.
- Generic feature ioctl: `struct vfio_device_feature` with `VFIO_DEVICE_FEATURE_GET`, `SET`, and `PROBE`, plus feature IDs for PCI VF tokens, migration, low power, DMA logging, bus master control, dma-buf export, and precopy-info v2.
- IOMMU APIs: `struct vfio_iommu_type1_info`, `vfio_iommu_type1_dma_map`, `vfio_iommu_type1_dma_unmap`, dirty page structures, SPAPR TCE info/window/register structures, and EEH PE operation structures.

## Control Flow

The header documents expected ioctl sequencing. Legacy userspace opens `/dev/vfio/vfio`, checks the API and extensions, opens an IOMMU group fd, verifies viability, sets the group container, selects an IOMMU, obtains device fds, discovers regions/IRQs, maps DMA, and then configures interrupts or device-specific regions. Direct cdev-style operation uses `VFIO_DEVICE_BIND_IOMMUFD`, `VFIO_DEVICE_ATTACH_IOMMUFD_PT`, and `VFIO_DEVICE_DETACH_IOMMUFD_PT` to bind device fds to an `iommufd` address space.

The interrupt API is flag-driven: callers select an IRQ index/range and combine one data mode (`NONE`, `BOOL`, `EVENTFD`) with one action (`MASK`, `UNMASK`, `TRIGGER`). Migration is modeled as a finite state machine through `enum vfio_device_mig_state`; entering save or resume states may return a data fd, and userspace reads or writes opaque migration streams over that fd.

## Dependencies

This header depends on `<linux/types.h>`, `<linux/ioctl.h>`, and `<linux/stddef.h>` for fixed-width UAPI types, ioctl encoding, `__user`, flexible-array/counting annotations, and alignment types. It is integrated by bus-specific VFIO drivers and userspace VMMs that must preserve structure sizes, offsets, and reserved-field behavior.

## Integration Points

- `vfio_zdev.h` extends `vfio_device_info` capabilities for s390 zPCI devices using capability IDs declared here.
- `vfio_ccw.h` defines payloads for CCW region subtypes declared here.
- QEMU and similar VMMs use the group/container/device flow, eventfd IRQ binding, DMA maps, PCI reset discovery, and migration features.
- IOMMUFD integration links VFIO device fds to the newer IOMMUFD subsystem via device IDs and page-table IDs.
- Device live migration integrates both device-specific migration streams and IOMMU/type1 dirty-page tracking.

## Risks

The ABI is highly compatibility-sensitive: structure layout, ioctl numbers, enum values, and reserved fields cannot be changed casually. Callers must set `argsz` correctly and zero reserved fields to allow forward-compatible extension. DMA map/unmap and vaddr update flags can corrupt guest or host memory if the IOVA, size, permissions, or replacement virtual address do not match the contract. No-IOMMU mode explicitly lacks isolation and is dangerous. Migration state transitions are complex; incorrect state sequencing can corrupt device state or migration streams. Several APIs expose file descriptors or eventfds, so fd lifetime and `-1` de-assignment semantics are important.

## Test/Build Signals

Useful validation signals are UAPI header compilation, ioctl-number stability checks, 32-bit compatibility coverage, and userspace smoke tests that issue INFO ioctls with short and full `argsz` buffers. VFIO-specific tests should exercise group/container setup, IOMMU map/unmap, IRQ eventfd assignment, PCI hot reset ownership paths, IOMMUFD bind/attach/detach, dirty logging, and migration state transitions. Comments explicitly warn that new ioctls and fields must remain extensible and ABI-stable.
