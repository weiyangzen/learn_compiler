# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_ttm_pm.c

## Purpose
This file implements local-memory backup, restore, and recovery support for TTM-backed GEM objects during suspend/resume. It either evicts evictable local-memory objects to system memory or creates system-memory backup objects for pinned local-memory objects that must survive power loss.

## Important APIs/Data Structures
Public APIs are `i915_ttm_backup_free()`, `i915_ttm_recover_region()`, `i915_ttm_backup_region()`, and `i915_ttm_restore_region()`. The main private data structure is `struct i915_gem_ttm_pm_apply`, which embeds `i915_gem_apply_to_region` and carries `allow_gpu` and `backup_pinned` policy bits. Objects store backup references in `obj->ttm.backup`.

## Control Flow
Backup processing skips non-IOMEM resources and objects already backed up. If GPU migration is allowed and the object is evictable, it validates the BO into system placement. Otherwise, when pinned backup is requested and the object is not volatile or deferred to an early GPU phase, it creates a system-memory GEM object, locks and populates it, copies the original object into it through `i915_gem_obj_copy_ttm()`, waits for the copy, and stores the backup reference.

Restore processing skips objects without backups and, in non-GPU phases, waits for PM-early objects only. It locks the backup, validates/populates it if swapped out, copies backup contents back to the original object, waits for completion, clears the backup pointer, unlocks, and drops the backup reference. Recovery simply frees backup objects after partial failure.

## Dependencies
The file depends on `i915_gem_process_region()` iteration, TTM BO validation/population/waiting, system memory region creation, TTM object copy movement, and CCS auxiliary allocation flags for framebuffer backups.

## Integration Points
`i915_gem_pm.c` calls these helpers while suspending and resuming local-memory regions. The TTM object destructor calls `i915_ttm_backup_free()` to avoid leaking backup references.

## Risks
Pinned framebuffer objects may need CCS auxiliary state preserved to avoid display corruption. Backup and restore run under region iteration with wound/wait locking, so object lock errors must be propagated. Partial backup failures require recovery to drop backup references. Volatile objects are intentionally not backed up.

## Test/Build Signals
Runtime signals include suspend/resume on local-memory platforms, pinned-object backup phases, PM early/volatile allocation flags, and copy failures logged as device errors. Build coverage requires TTM and memory-region PM helpers.
