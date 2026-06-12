# Research: sources/linux/include/uapi/drm/nouveau_drm.h

## Purpose

`nouveau_drm.h` defines the DRM userspace ABI for the Nouveau NVIDIA driver. It covers legacy channel allocation and pushbuf submission, GEM buffer creation and CPU synchronization, newer VM_BIND and EXEC interfaces, sync objects, SVM migration commands, zcull information queries, and device parameter discovery. The header bridges old Nouveau userspace and newer explicit virtual-memory submission models.

## Important APIs and Data Structures

Device metadata is queried with `struct drm_nouveau_getparam` and constants such as PCI IDs, framebuffer size, chipset ID, PTIMER time, exec-push maximum, VRAM BAR size, VRAM used, and VMA tile-mode support. Legacy channel APIs use `struct drm_nouveau_channel_alloc`, `drm_nouveau_channel_free`, notifier allocation, and GPU object free structures.

GEM memory is described by domain flags for CPU, VRAM, GART, mappable, coherent, and no-share usage plus tiling flags. `struct drm_nouveau_gem_info` carries handle, domain, size, offset, mmap handle, tile mode, and tile flags. `struct drm_nouveau_gem_new` wraps that with channel and alignment hints. Legacy pushbuffer submission uses arrays of `drm_nouveau_gem_pushbuf_bo`, relocation records, and push descriptors inside `struct drm_nouveau_gem_pushbuf`. CPU access uses `drm_nouveau_gem_cpu_prep` and `drm_nouveau_gem_cpu_fini`.

Modern synchronization uses `struct drm_nouveau_sync`, which supports binary syncobj and timeline syncobj handles. VM_BIND uses `struct drm_nouveau_vm_init` to split user/kernel VA space, `struct drm_nouveau_vm_bind_op` for map/unmap and sparse mappings, and `struct drm_nouveau_vm_bind` for batches of operations with optional async wait/signal syncs. Modern EXEC uses `struct drm_nouveau_exec_push` and `struct drm_nouveau_exec`, describing VA-based push-buffer mappings submitted to a channel with sync waits and signals.

Additional structures cover zcull hardware layout (`drm_nouveau_get_zcull_info`) and SVM initialization/bind (`drm_nouveau_svm_init`, `drm_nouveau_svm_bind`) with bitfield macros for command, priority, and target.

## Control Flow

Legacy userspace queries device parameters, allocates a channel, creates GEM BOs, populates pushbuf BO tables and relocations, submits through `DRM_IOCTL_NOUVEAU_GEM_PUSHBUF`, and brackets CPU access with CPU_PREP/CPU_FINI. Modern userspace initializes a VA split with `VM_INIT` before creating BOs or channels, creates buffers, maps them into GPU VA with `VM_BIND`, and submits VA ranges with `EXEC`. Async VM_BIND operations can wait on and signal Nouveau sync objects; synchronous VM_BIND rejects sync arrays.

SVM flow initializes unmanaged address space, then issues bind commands such as migration to GPU VRAM through encoded header fields. Zcull information is queried separately for render-state allocation and save/restore sizing.

## Dependencies

The header includes `drm.h` and depends on DRM GEM handles, syncobjs, timeline syncobjs, mmap handles, command channels, GPU virtual address spaces, sparse mappings, NVIDIA tiling and zcull hardware concepts, and SVM memory migration infrastructure. It also defines `DRM_NOUVEAU_EVENT_NVIF`, indicating event integration with Nouveau's NVIF path outside the structures shown here.

## Integration Points

Mesa Nouveau, NVK, diagnostic tools, and compatibility layers consume this ABI. Legacy pushbuf fields integrate with older Gallium command submission, while VM_BIND and EXEC integrate with Vulkan-style explicit VA management. Sync object arrays connect Nouveau work with DRM-wide synchronization. GEM domains and tile-mode flags integrate memory allocation with display, CPU mapping, and GPU engines. Zcull queries inform render backends that need depth-culling context storage.

## Risks

The main risk is maintaining two submission models without confusing their sequencing rules. `VM_INIT` must happen before BOs or channels are created for VM_BIND userspace; otherwise it fails. Async VM_BIND permits sync objects, while synchronous VM_BIND does not. Sparse unmap semantics are subtle because unmapping a memory-backed mapping in a sparse region recreates sparse mappings, and removing a sparse region requires the sparse flag. Legacy pushbuf arrays have maximum counts and relocation semantics that must be respected. Domain, tiling, and cache coherency flags are hardware-sensitive. SVM header bitfields must stay within the valid mask.

## Test and Build Signals

Build tests should verify ioctl macro generation and C/C++ inclusion. Runtime tests should cover getparam values, GEM create/info/CPU_PREP/CPU_FINI, legacy channel allocation and pushbuf submission on supported stacks, VM_INIT ordering, VM_BIND map/unmap/sparse operations, async VM_BIND sync signaling, EXEC push submission, zcull info retrieval, and SVM migrate command validation. Negative tests should check invalid op flags, nonzero padding, VM_INIT after channel/BO creation, sync arrays on synchronous VM_BIND, oversized push/reloc/BO counts, and SVM headers with bits outside `NOUVEAU_SVM_BIND_VALID_MASK`.
