# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_gem.c

## Purpose
This file implements AMDGPU GEM object lifecycle and userspace buffer-management IOCTLs. It bridges DRM GEM handles, TTM buffer objects, AMDGPU VM mappings, userptr/HMM registration, syncobj-based VM update synchronization, metadata, mmap, dumb buffers, debugfs reporting, and per-file eviction fences.

## Important APIs and Data Structures
Key APIs include `amdgpu_gem_object_create()`, `amdgpu_gem_force_release()`, `amdgpu_gem_create_ioctl()`, `amdgpu_gem_userptr_ioctl()`, `amdgpu_gem_mmap_ioctl()`, `amdgpu_gem_wait_idle_ioctl()`, `amdgpu_gem_metadata_ioctl()`, `amdgpu_gem_va_ioctl()`, `amdgpu_gem_op_ioctl()`, `amdgpu_gem_list_handles_ioctl()`, `amdgpu_mode_dumb_create()`, `amdgpu_mode_dumb_mmap()`, `amdgpu_gem_timeout()`, and `amdgpu_debugfs_gem_init()`. `amdgpu_gem_object_funcs` defines GEM callbacks for free/open/close/export/vmap/mmap/fault.

## Control Flow
Object creation wraps `amdgpu_bo_create_user()` and returns a DRM GEM object. GEM open validates userptr ownership and always-valid rules, locks the BO and VM root with `drm_exec`, adds BO-VA tracking, and attaches eviction fences. Close detaches fences, removes BO-VA state, clears freed VM mappings, and fences cleanup. Creation IOCTL validates domains/flags, handles TMZ and special GDS/GWS/OA cases, retries with relaxed CPU-access or GTT fallback, then creates a handle. VA IOCTL validates address ranges and flags, waits input syncobjs, updates BO mappings, optionally updates page tables immediately, and exports a syncobj/timeline fence. Other IOCTLs handle userptr, mmap offsets, idle waits, metadata, placement/query operations, handle listing, and dumb buffers.

## Dependencies
The file depends on DRM GEM/TTM helpers, DRM exec, syncobj and fence-chain APIs, DMA-buf import/export, HMM/userptr support, AMDGPU BO, VM, display, XGMI, eviction fence, KFD validation, and debugfs.

## Integration Points
`amdgpu_drv.c` registers these IOCTLs and dumb-buffer callbacks. VM code owns page-table operations called from VA updates. BO code provides allocation, reservation, tiling/metadata, and mmap offsets. User queue eviction fences attach during GEM open. PRIME uses the object export hook.

## Risks
This is a high-risk UAPI surface: flag validation, handle lifetime, user pointers, syncobj waits, VM address holes, and timeline fences must remain ABI-compatible. Locking uses `drm_exec` with retry-on-contention; missing a lock can corrupt BO/VM state, while wrong lock order can deadlock. Userptr write access requires MMU notifier registration. The source contains duplicated `goto retry;` and duplicated PRT assignment lines, which are harmless but signal areas to review carefully before editing.

## Test and Build Signals
Build signals include AMDGPU with GEM, TTM, HMM, syncobj, DMA-buf, debugfs, and display support. Runtime tests should cover GEM create in VRAM/GTT/CPU domains, userptr validation, mmap and page faults, wait-idle timeout semantics, metadata get/set, VA map/unmap/replace/clear with syncobj timelines, PRIME import/export, dumb buffer creation, process handle listing, and debugfs `amdgpu_gem_info`.
