# Research: sources/linux/drivers/gpu/drm/i915/gvt/dmabuf.c

## Purpose
`dmabuf.c` exposes vGPU display planes as dma-buf file descriptors through VFIO graphics plane queries. It decodes guest plane state, validates framebuffer memory, tracks exported plane objects, creates proxy GEM objects backed by guest pages, and manages dma-buf object lifetime.

## Important APIs and Data Structures
Public APIs are `intel_vgpu_query_plane()`, `intel_vgpu_get_dmabuf()`, and `intel_vgpu_dmabuf_cleanup()`. Important internals include `intel_vgpu_gem_ops`, `vgpu_gem_get_pages()`, `vgpu_gem_put_pages()`, `vgpu_gem_release()`, `vgpu_create_gem()`, `vgpu_get_plane_info()`, object lookup helpers, and `update_fb_info()`. It uses `struct intel_vgpu_fb_info`, `struct intel_vgpu_dmabuf_obj`, `vfio_device_gfx_plane_info`, `drm_i915_gem_object`, scatter-gather tables, IDR allocation, and krefs.

## Control Flow
`intel_vgpu_query_plane()` validates VFIO flags, decodes primary or cursor plane info, validates size/alignment/GGTT range, then either reuses an existing dmabuf object with matching framebuffer metadata or allocates a new IDR-backed object. `intel_vgpu_get_dmabuf()` looks up the ID, creates a read-only proxy GEM object, exports it with PRIME, obtains a file descriptor, and adjusts the initial reference taken between query and get. GEM `get_pages` reads GGTT PTEs for the guest framebuffer, pins guest DMA pages, and builds an SG table. Cleanup detaches all dmabuf objects from the vGPU and drops pending initial refs.

## Dependencies
The file depends on VFIO gfx plane ABI flags, DRM fourcc/modifiers, i915 GEM PRIME export, guest plane decoders, GVT DMA pin/unmap helpers, GGTT validation, IDR and kref lifetime management, and the host GGTT page table.

## Integration Points
KVMGT/VFIO plane query and get-dmabuf ioctls call these APIs. Display plane decoder code supplies primary/cursor metadata. Userspace display consumers receive dma-buf fds exported from proxy GEM objects. vGPU teardown calls cleanup to orphan or release exported objects.

## Risks
Guest memory pinning and unmapping must be balanced across GEM page lifetime and vGPU teardown. Query/get has a race window handled by `initref`; mistakes can leak or prematurely free dmabuf objects. Framebuffer size and tiling calculations must match decoded plane format. `vgpu_gem_put_pages()` iterates using `fb_info->size`, which represents bytes, so correctness depends on surrounding expectations and may be fragile.

## Test and Build Signals
Runtime signals include successful VFIO plane probe/query, valid dmabuf IDs, successful fd creation, correct dma-buf content, and absence of invalid GMA or unaligned framebuffer errors. Build coverage comes from linking against GEM PRIME and VFIO graphics plane APIs.
