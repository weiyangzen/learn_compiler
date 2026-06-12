# Research: sources/linux/drivers/gpu/drm/i915/gvt/dmabuf.h

## Purpose
`dmabuf.h` declares the GVT dma-buf export data structures and public APIs for querying and retrieving vGPU display plane buffers.

## Important APIs and Data Structures
`struct intel_vgpu_fb_info` records guest framebuffer start address, GPA, DRM format/modifier, dimensions, stride, size, cursor position/hotspot, and back-pointer to its dmabuf object. `struct intel_vgpu_dmabuf_obj` tracks the owning vGPU, framebuffer info, dmabuf ID, kref, initial-query reference flag, and list node. Public APIs are `intel_vgpu_query_plane()`, `intel_vgpu_get_dmabuf()`, and `intel_vgpu_dmabuf_cleanup()`.

## Control Flow
There is no local executable flow. The intended sequence is query plane to allocate or reuse an ID and fill plane metadata, get dmabuf to convert that ID into a dma-buf fd, and cleanup during vGPU teardown.

## Dependencies
The header depends on Linux `kref` and type definitions, and forward-declares `struct intel_vgpu`.

## Integration Points
KVMGT/VFIO display paths include this header to expose vGPU plane buffers to userspace. `dmabuf.c` owns the implementation and lifetime semantics.

## Risks
The structures are shared across query/get/lifetime paths, so fields such as `initref`, `vgpu`, and `info->obj` must remain consistent. Size fields are 32-bit in the exported info structure, so very large planes require careful bounds handling in implementation.

## Test and Build Signals
Compile/link signals catch API drift. Runtime signals come from successful VFIO dma-buf query/get flows and correct cleanup when a vGPU is destroyed.
