# Research: sources/linux/include/uapi/drm/vmwgfx_drm.h

## Purpose
This header defines the VMware SVGA/vmwgfx DRM UAPI. It exposes device queries, buffer allocation, contexts, classic and guest-backed surfaces, command submission, fences/events, presentation/readback, overlays, shaders, CPU synchronization, extended contexts, host messaging, and MKS statistics records.

## Important APIs/Data Structures
The ioctl number space includes `GET_PARAM`, `ALLOC_BO`/legacy `ALLOC_DMABUF`, `HANDLE_CLOSE`/legacy unref, cursor bypass, stream control/claim/unref, context create/unref, surface create/ref/unref, `EXECBUF`, 3D caps, fence wait/signaled/unref/event, present/readback, update layout, shader create/unref, guest-backed surface create/ref, `SYNCCPU`, extended context create, extended GB surface create/ref, `MSG`, and MKS stat reset/add/remove. Important structs and unions include `drm_vmw_getparam_arg`, context and surface args, mip `drm_vmw_size`, `drm_vmw_execbuf_arg`, `drm_vmw_fence_rep`, BO allocation replies, stream and cursor records, fence wait/signaled/event records, present/readback/layout records, shader records, GB surface create/ref records, synccpu records, extended context/surface records, message args, and MKS stat add/remove records.

## Control Flow
Userspace first queries capabilities such as 3D support, FIFO caps, memory limits, screen target, DX/SM/GL support, and device ID. It allocates BOs and surfaces, creates contexts, submits SVGA command buffers through `EXECBUF`, and receives fence information for completion tracking or exported fence fds. Presentation paths place surfaces into framebuffers or read back framebuffer contents. Guest-backed surface APIs create surfaces with backup buffers and richer flags. CPU access is bracketed with `SYNCCPU` grab/release. Auxiliary paths handle overlays, cursor bypass, shaders, messages, layout updates, and guest statistics.

## Dependencies
The header includes `drm.h` and depends on DRM ioctl encoding, `struct drm_event`, fixed-width UAPI types, VMware SVGA3D command and surface definitions outside this file, fence fd semantics, and userspace pointer fields encoded as `__u64`. Compatibility aliases preserve older dmabuf/unref names over newer BO/handle names.

## Integration Points
The ABI integrates with VMware guest userspace drivers, Mesa winsys code, host SVGA command processing, DRM/KMS presentation, fence events on the DRM fd, guest-backed memory objects, CPU/GPU synchronization, and MKS guest statistics plumbing. Extended surface/context APIs bridge newer DX-class features while retaining older ioctls.

## Risks
This is a broad ABI with many historical aliases, so ioctl numbers and union layouts must remain stable. Execbuf command buffers, imported/exported fence fds, surface dimensions/mip levels, backup buffer handles, and user pointers are validation-heavy. Fence reporting has nuanced error semantics. `SYNCCPU` can block command submission unless flags are chosen carefully. Message and MKS stat pointers require strict length and alignment validation.

## Test/Build Signals
Signals include UAPI header compilation, Mesa/vmwgfx userspace build coverage, getparam capability tests, BO allocation/map/close tests, context and surface lifecycle tests, execbuf with fence import/export, fence wait/event tests, present/readback tests, GB and extended surface create/ref tests, synccpu grab/release behavior, message ioctl coverage, and MKS stat add/remove validation.
