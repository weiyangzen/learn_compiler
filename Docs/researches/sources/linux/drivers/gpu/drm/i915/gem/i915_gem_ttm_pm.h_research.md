# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_ttm_pm.h

## Purpose
This header declares TTM GEM power-management backup, recovery, restore, and per-object backup-free helpers.

## Important APIs/Data Structures
It defines backup policy flags `I915_TTM_BACKUP_ALLOW_GPU` and `I915_TTM_BACKUP_PINNED`. It declares `i915_ttm_backup_region()`, `i915_ttm_recover_region()`, `i915_ttm_restore_region()`, and internal `i915_ttm_backup_free()`.

## Control Flow
There is no executable control flow. The flags control whether backup/restore may use GPU migration and whether pinned objects should receive explicit system-memory backup objects.

## Dependencies
The header includes Linux types and forward-declares `intel_memory_region` and `drm_i915_gem_object`.

## Integration Points
GEM PM code uses the region-level declarations during suspend/resume. TTM object destruction uses `i915_ttm_backup_free()` to clear any retained backup object.

## Risks
Calling backup/restore with incomplete flags can intentionally defer some objects to a later PM phase; callers must sequence phases correctly. Backup references must be freed to avoid object leaks.

## Test/Build Signals
Compilation of GEM PM and TTM backend validates this header. Runtime coverage comes from local-memory suspend/resume and failure recovery.
