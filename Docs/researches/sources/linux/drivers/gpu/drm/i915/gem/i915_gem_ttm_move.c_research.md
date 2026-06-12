# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_ttm_move.c

## Purpose
This file implements TTM memory movement for i915 GEM objects. It prepares objects for migration, chooses GPU blit or CPU memcpy movement, handles fallback/error interception, updates GEM domains/cache/region state after moves, and provides an explicit TTM-object copy helper.

## Important APIs/Data Structures
Important functions are `i915_ttm_move_notify()`, `i915_ttm_adjust_domains_after_move()`, `i915_ttm_adjust_gem_after_move()`, `i915_ttm_move()`, and `i915_gem_obj_copy_ttm()`. Key internal structures are `i915_ttm_memcpy_arg`, `i915_ttm_memcpy_work`, `i915_refct_sgt`, `i915_deps`, TTM resources/TTs, and migration fences. Selftest controls include `i915_ttm_migrate_set_failure_modes()` and `i915_ttm_migrate_set_ban_memcpy()`.

## Control Flow
Before a TTM move, `i915_ttm_move_notify()` unbinds active GPU mappings asynchronously and drops current GEM page state. `i915_ttm_move()` handles initial/null resources, multi-hop through system memory when required, purges DONTNEED objects, populates TT pages for destination requirements, obtains a destination SG table, gathers reservation dependencies, and calls the internal move path.

The internal move path first attempts accelerated migration through the GT migrate context when allowed. If a GPU fence is produced, it may arm async memcpy/error-intercept work so a failed GPU migration can fall back or quarantine the object. If acceleration is unavailable or fails with recoverable errors, it synchronizes dependencies and performs CPU memcpy when both source and destination are mappable and CCS constraints allow it. After cleanup, the move updates TTM/GEM domains, cached I/O SG state, LRU priority, memory flags, cache coherency, and region association.

## Dependencies
The file depends on DRM TTM move helpers, i915 TTM resource SG conversion, memory-region I/O mappings, GT migrate clear/copy commands, engine PM, dma-fence callbacks, reservation dependency helpers, and GEM object unbind/page lifecycle functions.

## Integration Points
TTM core calls `i915_ttm_move()` through the TTM device function table. The TTM backend calls adjustment helpers after populate/move. PM backup/restore and other internal paths use `i915_gem_obj_copy_ttm()` to copy between TTM-backed GEM objects.

## Risks
Migration failure handling is safety-critical: if GPU migration fails and memcpy is not allowed, the object is marked `unknown_state` and GTs are wedged to prevent unsafe future access. Async callback/fence lifetime management must balance object and SG-table references. CCS objects, nonmappable resources, and local-memory visibility constraints restrict CPU fallback.

## Test/Build Signals
Selftest failure-mode hooks directly target GPU migration failure, work allocation failure, and memcpy bans. Runtime signals include TTM eviction/migration, local-to-system and system-to-local moves, fence cleanup paths, dependency waits, and object copy operations used by PM.
