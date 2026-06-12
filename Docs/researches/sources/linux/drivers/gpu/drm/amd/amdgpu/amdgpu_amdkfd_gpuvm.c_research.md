# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gpuvm.c

## Purpose
This file implements the AMDGPU side of KFD GPU virtual memory management. It allocates and frees KFD-owned GPU memory, attaches those allocations to one or more `amdgpu_vm` instances, maps and unmaps them in GPU page tables, handles peer-device DMA mappings, imports/exports DMA-BUF objects, tracks per-process eviction fences, and restores BO mappings after eviction or userptr invalidation.

## Important APIs/Data Structures
- Global memory accounting is held in `kfd_mem_limit`, with system, TTM, and per-XCP VRAM counters guarded by `mem_limit_lock`.
- `struct kgd_mem` instances are the core KFD memory objects. This file fills their BO pointer, VA, domain, allocation flags, attachment list, DMA-BUF handle, sync object, process pointer, and import/userptr state.
- `struct kfd_mem_attachment` links one `kgd_mem` to a VM-specific `amdgpu_bo_va`, target `amdgpu_device`, attachment type (`SHARED`, `USERPTR`, `DMABUF`, `SG`), mapped state, PTE flags, and VA.
- `struct amdkfd_process_info` owns the per-process VM list, KFD BO lists, userptr valid/invalid lists, eviction fence, notifier locks, delayed restore work, PID, and CRIU notification gate.
- Public entry points include memory limit helpers, VM acquire/destroy, allocate/free/map/unmap/sync memory, userptr eviction/restore, GTT BO kernel mapping, DMA-BUF import/export, GWS add/remove, tile config, mapped-to-device checks, and debugfs memory-limit reporting.

## Control Flow
- Initialization sets KFD memory limits from system RAM and TTM page limits, then reservations in `amdgpu_amdkfd_reserve_mem_limit()` check requested allocation flags against system, TTM, and VRAM availability before updating counters.
- `amdgpu_amdkfd_gpuvm_alloc_memory_of_gpu()` chooses BO domain and BO type from KFD allocation flags, reserves accounting, creates a GEM object, assigns handles and VM access, initializes `kgd_mem`, places it on the process validation list, then handles special setup for userptr, doorbell/MMIO SG BOs, or ordinary evictable BOs.
- Mapping first ensures the memory is attached to the VM with `kfd_mem_attach()`. Attach may reuse the original BO, create an SG BO for userptr/doorbell/MMIO peer access, or import via DMA-BUF for peer GTT/VRAM. It then reserves the BO/VM, validates page tables, maps `amdgpu_vm_bo_map()`, DMA maps as needed, updates PTEs, updates PDEs, and increments mapping counts.
- Unmapping reserves mapped VMs, clears VM mappings, syncs page-table update fences, flips attachment state, decrements mapping counts, and later free-time detach removes VM BO metadata and drops GEM references.
- Eviction restore has two paths: ordinary process BO restore reserves all VMs/BOs, validates BO placement, updates KFD and non-KFD VM mappings, waits on sync fences, replaces the eviction fence if signaled, and attaches the new fence; userptr restore runs from a delayed worker that updates HMM page ranges, validates invalid userptr BOs, updates PTEs, confirms ranges, and resumes KFD queues.
- CRIU support blocks MMU notifications during restore, marks userptr BOs invalid, and schedules restoration after resume.

## Dependencies
- Internal AMDGPU subsystems: GEM/BO creation and reservation, TTM placement/validation, VM BO mapping and page-table updates, sync objects, xGMI peer checks, HMM userptr registration/ranges, DMA-BUF PRIME import/export, and KFD eviction fences.
- Kernel facilities: DMA mapping, scatter-gather tables, MMU interval notifiers, delayed workqueues, PID/mm references, RCU fence replacement, DRM execution contexts, and DMA reservation objects.
- KFD interfaces and constants from `kfd_priv.h`, `kfd_ioctl.h`, SMI restore event notification, and KFD queue quiesce/resume callbacks.

## Integration Points
- KFD process and queue management call these routines to acquire compute VMs, allocate KFD memory, map/unmap memory into process address spaces, synchronize memory operations, and restore after eviction.
- AMDGPU VM and TTM eviction paths depend on the eviction fence bookkeeping done here to stop queues while BOs or page tables move.
- Peer GPU access integrates through xGMI hive checks, PCI peer accessibility, DMA-BUF import/export, and per-device SG BOs.
- HMM/MMU notifier integration makes userptr mappings coherent with CPU virtual address changes.
- Debugfs can expose KFD system and TTM memory accounting when `CONFIG_DEBUG_FS` is enabled.

## Risks
- Lock ordering is delicate: process locks, notifier locks, memory locks, DRM execution contexts, BO reservations, and VM PD locks must not be rearranged casually.
- Memory accounting can become negative or overly restrictive if every allocation/free error path does not balance reservation and unreservation, especially for APU VRAM-as-GTT and XCP partitioned VRAM.
- Userptr restore runs concurrently with MMU invalidation and process teardown; stale ranges, missed invalidation counts, or wrong queue resume timing can cause GPU faults or stalled queues.
- Peer-device attachment paths differ for shared, userptr SG, doorbell/MMIO SG, and DMA-BUF BOs; incorrect attachment type or DMA unmap handling can leak mappings or program invalid PTEs.
- Eviction fence replacement warns on unsignaled old fences because waiters could hang forever; callers must only replace after a real eviction/restore boundary.
- AQL queue memory maps the same backing allocation twice, so size and VA arithmetic must preserve the half-size allocation invariant.

## Test/Build Signals
- Compile coverage needs KFD, TTM, HMM, DMA-BUF, xGMI, and debugfs configuration combinations.
- Runtime signals include KFD memory allocation ioctls for VRAM/GTT/userptr/doorbell/MMIO, multi-GPU peer mapping, DMA-BUF import/export, queue eviction/restore, CRIU resume, and GWS add/remove paths.
- Useful fault-injection targets are BO creation failure, reservation contention, page-table update failure, DMA map failure, MMU invalidation races, and memory-limit exhaustion.
- Debugfs `kfd_debugfs_kfd_mem_limits()` output can confirm system and TTM counters after allocation/free stress.
