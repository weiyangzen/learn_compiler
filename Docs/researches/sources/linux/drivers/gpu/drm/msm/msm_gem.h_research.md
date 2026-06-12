# Research: sources/linux/drivers/gpu/drm/msm/msm_gem.h

## Purpose
Defines msm GEM/VM/VMA/submit data structures, internal BO flags, helper prototypes, lock helpers, purgeability predicates, and submit reference helpers shared across msm DRM memory and GPU submit code.

## Important APIs and Data Structures
`struct msm_gem_vm` extends `drm_gpuvm` with scheduler, preallocation throttle, kernel-managed `drm_mm`, MMU pointer/lock, PID, last fence, VM update log, fault count, managed/unusable state. `struct msm_gem_vma` extends `drm_gpuva` with a kernel-managed `drm_mm_node` and mapped flag. `struct msm_gem_object` extends `drm_gem_object` with flags, madvise state, vmap count, global list node, pages, sg_table, vaddr, debug name, metadata, pin count, and KMS VMA reference count. `struct msm_gem_submit` tracks a GPU submission, scheduler job, fences, queue, VM, ring, command buffers, BO list, and lifetime flags.

## Control Flow
The header provides no standalone execution, but it defines expected object lifecycle phases: VM/VMA creation and mapping, GEM page/IOVA pinning, CPU access, madvise/purge/evict, submit refcounting, and eventual object/free cleanup. Inline lock helpers wrap dma_resv locking; `msm_gem_lock_vm_and_obj()` uses `drm_exec` to acquire VM and object locks safely.

## Dependencies
Depends on msm MMU declarations, DRM exec, DRM GPUVM, DRM scheduler, dma_resv, kref, and central msm driver declarations. Many prototypes are implemented in `msm_gem.c`, PRIME code, VM_BIND code, shrinker code, and submit code outside this listed subset.

## Integration Points
Included by the main driver, GEM core, PRIME, framebuffer, fbdev, submit, GPU, and debugfs paths. It is the memory-management contract between UAPI ioctls, KMS scanout, dma-buf sharing, VM_BIND, GPU scheduling, and shrinker/debug tooling.

## Risks
The distinction between kernel-managed and userspace-managed VM is central; VM_BIND allows multiple VMAs per BO, while legacy paths often assume one VMA per VM. `vma_ref` exists to avoid harmful reference loops for lazily retained KMS VMAs. Locking helpers must be used for operations touching both a VM and BO. Predicate helpers assume object locks and LRU state are valid. `MSM_BO_STOLEN` and `MSM_BO_MAP_PRIV` are internal-only flags and should not leak as UAPI flags.

## Test and Build Signals
Build matrix should include DRM GPUVA and scheduler support plus KMS and render-only configurations. Runtime validation is indirect through GEM allocation, VM_BIND, PRIME sharing, framebuffer scanout, shrinker behavior, and GPU submit/retire tests.
