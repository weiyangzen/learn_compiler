# Research: sources/linux/include/uapi/drm/msm_drm.h

## Purpose

`msm_drm.h` defines the userspace ABI for Qualcomm Adreno/MSM GPUs through DRM. It provides device parameter queries, GEM allocation and metadata, CPU preparation/finalization, command-stream submission with relocations and fences, VM_BIND address-space management, fence waiting, memory-pressure advice, and submitqueue management. The header documents backward-compatibility constraints because these structs are shared directly between userspace and the kernel.

## Important APIs and Data Structures

The header defines pipe IDs (`MSM_PIPE_*`) and helper masks, a 32/64-bit-safe `struct drm_msm_timespec`, and many `MSM_PARAM_*` values for GPU ID, GMEM, chip ID, timestamp, VA range, fault counters, ray tracing, UBWC/macrotile settings, PRR, VM_BIND enablement, and AQE. `struct drm_msm_param` is used for both `GET_PARAM` and `SET_PARAM`, with optional pointer-sized data described by `value` and `len`.

GEM allocation uses `struct drm_msm_gem_new` and flags for scanout, GPU-readonly, private/no-share objects, and cache modes. `struct drm_msm_gem_info` multiplexes metadata operations such as mmap offset, IOVA get/set, debug names, flags, and userspace metadata. CPU access is mediated by `drm_msm_gem_cpu_prep` and `drm_msm_gem_cpu_fini`.

Submission is described by `struct drm_msm_gem_submit`, which contains a BO table (`drm_msm_gem_submit_bo`), command table (`drm_msm_gem_submit_cmd`), optional reloc arrays (`drm_msm_gem_submit_reloc`), fence fd input/output, queue ID, and syncobj arrays. Flags select implicit-sync suppression, sync-file fences, syncobj input/output, sudo execution, and sequence-number input. VM_BIND adds `struct drm_msm_vm_bind_op` and `struct drm_msm_vm_bind`, supporting map, unmap, and null-map operations plus fence and syncobj synchronization.

Other APIs include `struct drm_msm_wait_fence`, `drm_msm_gem_madvise`, `drm_msm_submitqueue`, and `drm_msm_submitqueue_query`. Ioctl IDs run from `DRM_MSM_GET_PARAM` through `DRM_MSM_VM_BIND`.

## Control Flow

A userspace driver queries GPU capabilities and VA ranges, optionally enables VM_BIND before creating BOs or VM_BIND submitqueues, then allocates GEM buffers. In legacy IOVA mode, userspace can query or set a buffer IOVA with GEM_INFO. In VM_BIND mode, userspace manages IOVA ranges explicitly through bind operations and omits the submit BO table from submissions because residency is defined by VM bindings.

For command submission, userspace creates or uses a submitqueue, builds a BO table and command descriptors, optionally supplies relocation arrays sorted by increasing `submit_offset`, and submits with fences or syncobjs for dependency management. Completion can be observed through returned fence sequence numbers, fence fds, syncobjs, or `WAIT_FENCE`. CPU access to a BO should be bracketed by CPU_PREP and CPU_FINI unless using documented no-sync behavior. BO cache management can use `MADVISE` to let the kernel discard backing pages under pressure.

## Dependencies

The file includes `drm.h` and depends on DRM GEM handles, sync-file fds, DRM syncobjs including timeline points, mmap offsets, dma-buf sharing rules, per-process page tables, GPU IOVA management, and DRM scheduler priorities. Its C++ compatibility section renames the relocation field `or` to `_or` under C++ because `or` is a keyword.

## Integration Points

Mesa Freedreno and Turnip-style Vulkan userspace drivers are natural consumers. The submit path integrates with Adreno command streams and GMEM workflows. Fence fds and syncobjs integrate with KMS, compositors, and cross-device synchronization. GEM scanout and cache flags integrate with display and memory management. VM_BIND mode integrates with modern sparse residency and explicit virtual-address control, while submitqueues expose priority/preemption policy to user-mode schedulers.

## Risks

The header has multiple mode switches that userspace must respect. Once `MSM_PARAM_EN_VM_BIND` is enabled it cannot be disabled, and some legacy IOVA operations become invalid. VM_BIND mode changes submit semantics and fault recovery: when the VM becomes unusable, submissions can fail with pipe-like errors and recovery requires a new VM. Relocations must be sorted by increasing `submit_offset`. Private `MSM_BO_NO_SHARE` buffers have sharing and pinning restrictions. `MSM_SUBMIT_BO_NO_IMPLICIT` and `MSM_SUBMIT_NO_IMPLICIT` require userspace to provide correct explicit synchronization. Pointer-sized payloads use `__u64` plus `len`, so wrong lengths or strides can break compatibility. Padding and unknown flags must remain zero.

## Test and Build Signals

Compile checks should include C and C++ userspace because of the relocation `or` compatibility branch. Runtime tests should cover parameter get/set paths, GEM allocation/info/name/metadata, CPU prep/fini with timeout handling, submitqueue create/query/close, submit with relocations and sync mechanisms, `WAIT_FENCE`, `MADVISE` retained behavior, VM_BIND enablement, map/unmap/null-map operations, and VM_BIND plus submit error paths. Negative tests should verify invalid flag rejection, nonzero padding rejection, unsorted reloc rejection, illegal GEM_INFO operations after VM_BIND enablement, invalid queue IDs, and misuse of private BOs.
