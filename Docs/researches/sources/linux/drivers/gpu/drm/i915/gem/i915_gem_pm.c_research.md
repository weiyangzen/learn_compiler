# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_pm.c

## Purpose
This file coordinates GEM memory behavior across suspend, hibernation, freeze, and resume. It drains asynchronous work, prepares GTs for suspend, backs up and restores local memory through TTM helpers, shrinks objects for hibernation, and updates CPU cache/domain tracking so system sleep images contain coherent GEM contents.

## Important APIs/Data Structures
Public functions are `i915_gem_suspend()`, `i915_gem_backup_suspend()`, `i915_gem_suspend_late()`, `i915_gem_freeze()`, `i915_gem_freeze_late()`, and `i915_gem_resume()`. Internal helpers `lmem_suspend()`, `lmem_restore()`, and `lmem_recover()` iterate `intel_memory_region` instances and call TTM PM operations for local memory. The main state is `drm_i915_private.mm` shrink/purge lists and GT iteration through `for_each_gt()`.

## Control Flow
Basic suspend disables the userfault wakeref, waits for RCU callbacks, flushes the driver workqueue, asks each GT to prepare for suspend, and drains freed objects. Backup suspend first tries to evict unpinned local-memory objects with GPU migration, performs normal GEM suspend, then backs up remaining local-memory objects in increasingly conservative phases: GPU plus pinned, then pinned via memcpy. Any error frees partial backups through recovery.

Late suspend resets/quiesces GT state, walks shrink and purge lists, marks objects as CPU-written for hibernation assumptions, and flushes CPU caches if noncoherent objects require it. Freeze discards purgeable objects; late freeze shrinks all possible objects under runtime PM, drains frees, flushes caches, and moves shrink-list objects to CPU domain. Resume restores local memory before and after GT resume, wedging GTs if resume fails.

## Dependencies
The file depends on GT PM/request APIs, runtime PM wakerefs, GEM shrinker, TTM PM backup/restore helpers, RCU/workqueue primitives, and architecture cache flush support via `wbinvd_on_all_cpus()` on x86.

## Integration Points
It is called by the i915 driver’s system PM paths and delegates local-memory persistence to `i915_gem_ttm_pm.c`. It also interacts with shrinker lists maintained by page/backing-store code.

## Risks
The order of GT quiesce, cache flush, shrink, and backing-store removal is critical. Local-memory backup can fail and must recover partially backed-up objects. Non-x86 builds only warn for missing global cache flushes, which is a platform correctness risk. Resume failure wedges GTs to avoid silent corruption.

## Test/Build Signals
Build signals include x86/non-x86 cache-flush branches and TTM PM linkage. Runtime validation comes from suspend/resume, hibernation, local-memory backup/restore, and shrinker stress under PM transitions.
