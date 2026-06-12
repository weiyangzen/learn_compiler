# Research: sources/linux/include/uapi/drm/radeon_drm.h

## Purpose
This header defines the legacy and KMS public DRM UAPI for the Radeon driver. It spans old DRI/SAREA command processor state, command-buffer packet formats, texture and IRQ ioctls, memory-region management, and newer GEM/CS/VM query interfaces.

## Important APIs/Data Structures
Legacy state is represented by many `RADEON_UPLOAD_*`, `RADEON_EMIT_*`, `RADEON_CMD_*`, and `R300_CMD_*` constants, plus command-header unions `drm_radeon_cmd_header_t` and `drm_r300_cmd_header_t`. SAREA and context state use `drm_radeon_context_regs_t`, texture register structs, `drm_radeon_state_t`, and `drm_radeon_sarea_t`. Legacy ioctls include CP init/start/stop/reset/idle, swap/clear/vertex/indices/texture/cmd-buffer, getparam/setparam, memory alloc/free, IRQ emit/wait, and surface alloc/free. KMS/GEM structs include `drm_radeon_gem_info`, `gem_create`, `gem_mmap`, `pread`, `pwrite`, `set_domain`, `wait_idle`, `busy`, `gem_va`, `gem_op`, `gem_userptr`, `drm_radeon_cs_chunk`, `drm_radeon_cs_reloc`, `drm_radeon_cs`, and `drm_radeon_info`.

## Control Flow
Old userspace initializes the command processor, shares state through SAREA, uploads context/texture state, emits vertex or command-buffer ioctls, manages memory heaps, and synchronizes with IRQ sequence numbers. KMS-era userspace creates GEM BOs in CPU/GTT/VRAM domains, maps or reads/writes them, sets tiling and placement domains, optionally maps BOs into GPU virtual address space, and submits command streams as arrays of chunks for relocations, IBs, flags, and constant IBs. Query ioctls expose device IDs, pipe counts, tiling modes, firmware versions, usage counters, clock/temp data, and reset counters.

## Dependencies
The header includes `drm.h` and depends on DRM ioctl encoding, `struct drm_clip_rect`, `struct drm_tex_region`, `__user` pointer annotations, GEM handles, and kernel modesetting conventions. It also preserves contracts with old X server headers named in comments, making external userspace compatibility a direct dependency.

## Integration Points
Legacy paths integrate with DRI clients and X server SAREA state. KMS paths integrate with Mesa Radeon winsys code, libdrm, GEM memory management, command submission validation, tiling metadata, GPU VM mappings, PRIME-style handle management through core DRM, and userspace feature discovery through `DRM_IOCTL_RADEON_INFO`.

## Risks
The file is highly compatibility-sensitive: comments state that changing shared defines is illegal for backwards compatibility. Legacy structs contain native `unsigned long` and `__user` pointers, so architecture compatibility is a recurring risk. Command streams, relocations, and VM mappings are security-sensitive. Userptr is explicitly unreliable and requires fallback paths. Query and wait constants include historical quirks that cannot be cleaned up without breaking userspace.

## Test/Build Signals
Build signals include UAPI header compilation and old libdrm/Mesa/X server compatibility. Runtime signals should cover legacy command-buffer parsing, CP lifecycle ioctls, getparam/setparam compatibility, GEM creation and tiling, domain transitions, CS chunk validation, VM map/unmap result codes, info queries, and 32-bit userspace where applicable.
