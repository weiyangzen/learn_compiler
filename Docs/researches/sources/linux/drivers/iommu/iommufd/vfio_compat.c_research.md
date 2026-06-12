# Research: sources/linux/drivers/iommu/iommufd/vfio_compat.c

## Purpose

`vfio_compat.c` emulates the legacy VFIO container/IOMMU interface on top of iommufd. It manages a context-wide compatibility IOAS, supports VFIO type1 map/unmap/info/check-extension/set-IOMMU ioctls, exposes helpers for VFIO drivers, and bridges legacy ABI behavior to iommufd IOAS and `io_pagetable` operations.

## Important APIs/Data Structures

- `get_compat_ioas()` safely obtains `iommufd_ctx::vfio_ioas` under the object xarray lock.
- `iommufd_vfio_compat_ioas_get_id()` returns the current compatibility IOAS ID to VFIO integration code.
- `iommufd_vfio_compat_set_no_iommu()` marks a context as no-IOMMU if no compatibility IOAS exists.
- `iommufd_vfio_compat_ioas_create()` allocates and finalizes the default compatibility IOAS when a VFIO group needs one.
- `iommufd_vfio_ioas()` implements native iommufd operations to get, set, or clear the compatibility IOAS.
- `iommufd_vfio_map_dma()` and `iommufd_vfio_unmap_dma()` implement `VFIO_IOMMU_MAP_DMA` and `VFIO_IOMMU_UNMAP_DMA`.
- `iommufd_vfio_check_extension()`, `iommufd_vfio_set_iommu()`, and `iommufd_vfio_iommu_get_info()` emulate legacy query/setup calls.
- `iommufd_vfio_ioctl()` is the fallback dispatcher used by `main.c` for non-iommufd ioctl numbers.

## Control Flow

VFIO group attachment or native `IOMMU_VFIO_IOAS_SET` establishes `ictx->vfio_ioas`. Legacy map calls copy the VFIO type1 map structure, validate flags, translate read/write permissions into IOMMU protections, then map user pages into the compatibility IOAS. Legacy unmap calls either unmap all or unmap a requested range; when large pages were disabled for VFIO_TYPE1 semantics, the code cuts the IOVA range at requested boundaries before unmapping.

`VFIO_SET_IOMMU` validates no-IOMMU vs type1 mode, requires a compatibility IOAS, and disables large pages for old VFIO_TYPE1. `VFIO_IOMMU_GET_INFO` reports page-size support from attached domains and fills DMA-available and IOVA-range capabilities from the IOAS reserved tree.

## Dependencies

The file depends on VFIO UAPI structures, iommufd UAPI, `iommufd_private.h`, IOAS allocation, `io_pagetable` map/unmap/cut helpers, interval tree iteration, and IOMMU domain page-size data. Exported helpers use the `IOMMUFD_VFIO` namespace.

## Integration Points

`main.c` falls back to `iommufd_vfio_ioctl()` for ioctl numbers outside the iommufd command range and registers `/dev/vfio/vfio` when VFIO container compatibility is enabled. External VFIO code calls the exported compatibility helpers to create or query the IOAS and set no-IOMMU mode. IOAS and page-table code provide the backing mapping behavior.

## Risks

The compatibility layer must preserve legacy VFIO semantics while using iommufd internals. Risk areas include the singleton `vfio_ioas` pointer lifetime, no-IOMMU exclusion, legacy rlimit accounting differences, disabling large pages for split-unmap compatibility, and accurately reporting IOVA holes/page-size capabilities. Missing copy_to_user/copy_from_user checks would break the ABI or leak partial capability data.

## Test/Build Signals

Build coverage depends on `CONFIG_IOMMUFD_VFIO_CONTAINER` and VFIO headers. Runtime signals include VFIO container selftests or QEMU-style flows that open `/dev/vfio/vfio`, set type1 IOMMU, map/unmap DMA, query info caps, test no-IOMMU rejection/acceptance, and verify split unmap behavior with large pages disabled.
