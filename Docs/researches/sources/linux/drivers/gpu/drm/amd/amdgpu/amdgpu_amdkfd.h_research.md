# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd.h

## Purpose

This header defines the private interface between the AMDGPU kernel graphics driver and AMDKFD/HSA compute support. It collects shared memory-management types, process eviction state, KFD device state, GPUVM entry points, KFD lifecycle hooks, reset/suspend hooks, and conditional stubs for builds without HSA AMD support.

## Important APIs/Data Structures

- `enum TLB_FLUSH_TYPE`, `enum kfd_mem_attachment_type`, and `enum kgd_engine_type` describe flush modes, memory attachment classes, and firmware/engine selectors used by the bridge.
- `struct kfd_mem_attachment` records a GPU VA mapping to one `amdgpu_device`, including `amdgpu_bo_va`, mapped state, VA, and PTE flags.
- `struct kgd_mem` is the main KFD memory object wrapper around an AMDGPU BO, optional dma-buf or HMM range, attachment list, validation list, domain, VA, sync object, GEM handle, and import/AQL flags.
- `struct amdgpu_amdkfd_fence` embeds `dma_fence` for KFD eviction and records the owning `mm_struct`, timeline name, optional SVM BO, and KFD context id.
- `struct amdgpu_kfd_dev` binds an AMDGPU device to a KFD device, per-XCP VRAM accounting, reset work, DRM client, and HMM `dev_pagemap`.
- `struct amdkfd_process_info` tracks process-owned VMs, BOs, userptr validity lists, eviction fence, notifier state, context id, delayed restore work, and PID.
- The function declarations cover device probe/init/fini, suspend/resume, interrupt forwarding, IB submission, GPU reset coordination, scheduler control, GPUVM memory allocation/mapping/import/export, memory limits, RAS poison notification, and KGD-to-KFD callbacks.
- `read_user_wptr()` is a macro used by HQD load paths to read a pinned user write pointer with page faults disabled, optionally borrowing a user `mm` from a kernel thread.

## Control Flow

- AMDGPU-side lifecycle calls enter through `amdgpu_amdkfd_init()`, per-device probe/init functions, suspend/resume functions, reset pre/post handlers, interrupt forwarding, and teardown helpers.
- KFD memory flow starts with GPUVM acquisition, allocation/import of a `kgd_mem`, mapping to one or more GPUs through attachments, synchronization, unmapping, export, and free.
- Eviction flow is represented structurally here: process info owns an eviction fence, BO validation can fence memory, and KGD-to-KFD functions can schedule process eviction and restore.
- Conditional compilation gates real KFD callbacks behind `CONFIG_HSA_AMD` and SVM zone-device setup behind `CONFIG_HSA_AMD_SVM`; otherwise inline stubs preserve AMDGPU buildability without active KFD support.

## Dependencies

- Depends on Linux list, MM, kthread, workqueue, MMU notifier, memory remap, DRM client, dma-fence, and type definitions.
- Depends on AMDGPU VM, sync, XCP, BO, reset, interrupt, and RAS concepts through forward declarations and included AMDGPU headers.
- Consumes `kgd_kfd_interface.h` and `kfd_topology.h` as the cross-driver contract surface for KFD callbacks and topology/memory information.

## Integration Points

- Included by the listed `amdgpu_amdkfd_*` implementation files to share fence, memory, and lifecycle declarations.
- Exposes the GPUVM functions consumed by KFD memory management and the `kgd2kfd_*` callbacks consumed by AMDGPU device management.
- The per-generation files populate `struct kfd2kgd_calls` instances referenced through the KFD interface declared outside this header.
- XCP helpers and memory accounting macros connect KFD memory limits to partitioned GPU memory state.

## Risks

- This header is a broad private ABI. Field layout or prototype drift can break multiple generation-specific callback tables or GPUVM users at compile time or, worse, through mismatched semantics.
- `read_user_wptr()` intentionally avoids page faults to break lock cycles; using it on unpinned or unmapped memory would silently fail or skip expected state updates.
- Stub behavior under disabled HSA support returns benign defaults, so callers must not assume KFD work actually happened unless the configuration enables it.
- Process eviction, MMU notifier, BO validation, and restore state are intertwined; lock ordering around `amdkfd_process_info.lock`, BO lists, and notifier locks is a key correctness risk.

## Test/Build Signals

- Build signal: compiling AMDGPU with and without `CONFIG_HSA_AMD` and `CONFIG_HSA_AMD_SVM` validates the real declarations and inline stubs.
- Link signal: all generation-specific `kfd2kgd_calls` users must match the callback prototypes declared through the included interface.
- Runtime signal: successful KFD device init, suspend/resume, interrupt forwarding, GPU reset recovery, memory allocation/map/unmap, and process eviction/restore exercise the main contracts.
- Debug signal: KFD memory limit debugfs support is conditionally declared when debugfs is enabled.
