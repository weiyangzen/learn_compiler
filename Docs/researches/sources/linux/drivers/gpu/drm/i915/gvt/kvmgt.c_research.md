# Research: sources/linux/drivers/gpu/drm/i915/gvt/kvmgt.c

## Purpose
This file is the KVM/VFIO mediated-device frontend for Intel GVT. It registers the mdev/VFIO device, exposes PCI config/BAR/OpRegion/EDID regions, handles VFIO ioctls and mmap, manages KVM page tracking, maps guest pages for DMA, runs the GVT service thread, and wires GVT device initialization into the i915 GVT ops.

## Important APIs/Data Structures
- `struct intel_vgpu_regops`, `struct vfio_region`, and `struct vfio_edid_region` describe extra VFIO regions for Intel OpRegion and EDID.
- `struct kvmgt_pgfn` records GFNs currently protected through KVM write tracking.
- `struct gvt_dma` records cached guest-page DMA mappings in both GFN and DMA-address rbtrees with a `kref`.
- `intel_gvt_set_opregion()` and `intel_gvt_set_edid()` publish vendor/GFX VFIO regions.
- `intel_gvt_page_track_add()` and `intel_gvt_page_track_remove()` bridge GVT page-track requests to KVM write tracking.
- `intel_gvt_dma_map_guest_page()`, `intel_gvt_dma_pin_guest_page()`, and `intel_gvt_dma_unmap_guest_page()` manage guest DMA mapping cache entries.
- `intel_gvt_init_device()`, `intel_gvt_clean_device()`, and `intel_gvt_pm_resume()` implement the GVT ops exported to i915.

## Control Flow
Module init registers the GVT ops and the mdev driver. mdev probe allocates a `struct intel_vgpu` as a VFIO device and registers it. VFIO device init creates the vGPU, initializes the KVM protection table and DMA cache, and open registers KVM page-track notifiers, marks the vGPU attached, creates debugfs state, and activates the vGPU. Close reverses that path by releasing the vGPU, unregistering page tracking, destroying protection/DMA caches, and dropping MSI eventfd state.

VFIO read/write operations decode the VFIO region index. Config space is routed to config emulation, BAR0 to MMIO emulation, BAR2 to aperture access, and extra vendor/GFX regions to their `regops`. `mmap` exposes only the vGPU aperture through BAR2. Ioctls serve device info, region info with sparse mmap caps, IRQ info, MSI eventfd setup, reset, plane query, and dmabuf export. The service thread waits on `service_request`, emulates requested vblank events, and runs scheduling when requested.

## Dependencies
This file depends on Linux mdev, VFIO, KVM page-track notifier APIs, eventfd, DMA mapping, rbtrees, debugfs, kthreads, DRM EDID validation, i915/GVT device helpers, and the scheduler policy interface from this source subset. It calls into MMIO, config-space, opregion, EDID/display, GTT, command parser, workload scheduler, firmware, and debugfs subsystems.

## Integration Points
- `opregion.c` allocates the virtual OpRegion consumed by `intel_gvt_set_opregion()`.
- `page_track.c` registers logical page trackers, while this file performs the KVM write-protect operations and dispatches write callbacks.
- `mmio.c` handles BAR0 trap emulation behind VFIO read/write.
- `sched_policy.c` is called by the service thread when schedule requests are pending.
- `handlers.c`, `interrupt.c`, `mmio_context.c`, GTT, and workload scheduler are initialized as part of `intel_gvt_init_device()`.

## Risks
Lifecycle ordering is high risk: KVM notifiers, MSI eventfd contexts, DMA mappings, debugfs files, and vGPU activation must be unwound on every failure and close path. DMA cache correctness depends on rbtrees and refcounts staying synchronized under `cache_lock`; stale mappings can pin guest memory or leak DMA mappings. Page tracking requires `vgpu_lock` and attached status consistency. VFIO region offset arithmetic and partial read/write splitting must preserve guest-visible PCI semantics. The GFN cache lookup path contains unusual right-branch logic that deserves attention during maintenance.

## Test/Build Signals
Build signals include successful compilation against VFIO mdev/iommufd, KVM page-track, DRM EDID, and i915 GVT namespaces. Runtime signals include mdev type creation, successful `VFIO_DEVICE_GET_INFO`, BAR0 MMIO traps, BAR2 mmap/read/write, MSI setup, page-track callbacks, DMA map/unmap counters in debugfs, service-thread scheduling, and clean attach/detach without leaked cache entries.
