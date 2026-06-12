# Research: sources/linux/drivers/gpu/drm/radeon/radeon_gem.c

## Purpose
`radeon_gem.c` implements Radeon GEM object management and userspace memory ioctls. It creates BO-backed GEM objects, handles mmap faults, integrates PRIME callbacks, tracks per-file VM BO mappings, exposes GEM info/create/userptr/domain/mmap/busy/wait/tiling/VA/op ioctls, implements dumb buffer allocation, aligns scanout pitch, and provides GEM debugfs reporting.

## Important APIs and Data Structures
- `radeon_gem_object_create()` allocates a Radeon BO, wraps it as a GEM object, applies size/alignment/domain policy, and tracks it in `rdev->gem.objects`.
- `radeon_gem_object_funcs` supplies GEM free/open/close/export/pin/unpin/sg/vmap/vunmap/mmap/vm_ops callbacks.
- `radeon_gem_vm_ops` wires TTM VM fault/open/close/access operations through `radeon_gem_fault()`.
- Ioctl entry points include `radeon_gem_info_ioctl()`, `radeon_gem_create_ioctl()`, `radeon_gem_userptr_ioctl()`, `radeon_gem_set_domain_ioctl()`, `radeon_gem_mmap_ioctl()`, `radeon_gem_busy_ioctl()`, `radeon_gem_wait_idle_ioctl()`, `radeon_gem_set_tiling_ioctl()`, `radeon_gem_get_tiling_ioctl()`, `radeon_gem_va_ioctl()`, and `radeon_gem_op_ioctl()`.
- Dumb-buffer helpers are `radeon_align_pitch()`, `radeon_mode_dumb_create()`, and `radeon_mode_dumb_mmap()`.

## Control Flow
Object creation rounds alignment to at least a page, rejects objects larger than unpinned GTT capacity, tries the requested domain, falls back from VRAM-only to VRAM|GTT on allocation failure, records the creator PID, and appends the BO to the GEM object list under `gem.mutex`. GEM open/close attach or release BO VA state for Cayman+ devices with working acceleration, using per-file `struct radeon_vm`.

Mmap faults take the memory-clock read lock, reserve the TTM BO, notify Radeon placement logic, and delegate prefaulting to TTM. Userptr creation validates page alignment and flags, requires readonly or anonymous registered writable memory, creates a CPU-domain object, records the user pointer, optionally registers an MMU notifier, optionally validates into GTT, and creates a handle. VA ioctls validate VM support, reserved offsets, flags, operation type, and existing BO VA state before mapping/unmapping and opportunistically updating the VM page tables.

## Dependencies
This file depends on DRM GEM, DRM file/device, GEM TTM helpers, debugfs, TTM reservations/resources, DMA reservation fences, and Linux user address helpers. Radeon dependencies include BO creation/reserve/tiling/mmap offsets, TTM placement, memory domains, VM BO management, MMU notifier registration, PRIME helpers, HDP flush, GPU reset, and `exclusive_lock`.

## Integration Points
`radeon_drv.c` exposes these ioctls and dumb-buffer callbacks through the DRM driver. `radeon_display.c` and `radeon_fbdev.c` consume GEM objects as scanout buffers. Command submission and VM management use BO VA state created here. Fence and reset integration appears through lockup handling: `-EDEADLK` can trigger `radeon_gpu_reset()` and return `-EAGAIN`.

## Risks
Userptr handling is security-sensitive: writable mappings require anonymous memory plus MMU notifier registration, and mmap of userptr BOs is blocked. PRIME-shared BOs are rejected for VRAM-only domain migration and imported dma-bufs are rejected elsewhere for scanout, preserving migration assumptions. VA mapping must reject reserved ranges and unsupported flags to avoid breaking future ABI. GEM object list/debugfs traversal depends on proper list maintenance in BO lifetime code. Domain-setting is mostly a wait/validation stub, so callers must not assume it migrates eagerly.

## Test and Build Signals
Build should cover `CONFIG_DEBUG_FS`, PRIME helpers, userptr/MMU notifier support, and render-node ioctl paths. Runtime signals include successful GEM create/mmap/busy/wait/tiling ioctls, correct `RADEON_GEM_INFO` sizes after pinning, userptr rejection for invalid flags or unaligned addresses, VA map/unmap behavior on Cayman+ VM-enabled hardware, dumb buffer creation with expected pitch, and no BO leaks in `radeon_gem_info` after clients exit.
