# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_id_mgr.c

## Purpose
Implements the GuC context ID manager. It allocates and frees GuC IDs for submission and reserves high-end contiguous ID ranges for SR-IOV VF provisioning.

## Important APIs/Data Structures
- `xe_guc_id_mgr_init()` creates the bitmap with a total limit up to `GUC_ID_MAX`.
- `xe_guc_id_mgr_reserve_locked()` and `xe_guc_id_mgr_release_locked()` serve submission code under the GuC submission lock.
- `xe_guc_id_mgr_reserve()` and `xe_guc_id_mgr_release()` serve PF range allocation with internal locking.
- `xe_guc_id_mgr_print()` prints total, used count, and allocated ranges.

## Control Flow
Initialization validates nonzero limits, converts `~0` to `GUC_ID_MAX`, allocates a zeroed bitmap, stores `total`, and registers managed cleanup. Regular allocation searches from low IDs. PF range allocation with `retain` first checks capacity and then uses `find_last_zero_area()` to reserve the highest possible contiguous range, keeping low IDs for PF/submission use. Release clears the range and decrements `used`. Cleanup reports leaked IDs in debug builds.

## Dependencies
Uses Linux bitmap/mutex helpers, DRM managed cleanup, Xe assertions/logging, `GUC_ID_MAX`, and the GuC submission lock. It is embedded below `struct xe_guc` at `submission_state.idm`.

## Integration Points
GuC submission allocates queue/context IDs through the locked APIs. SR-IOV PF provisioning reserves VF context-ID ranges through the public range API. Diagnostic output is available through the printer.

## Risks
Locked APIs require callers to hold `submission_state.lock`. Range allocation policy intentionally differs from regular allocation; mixing APIs without respecting ownership could fragment or steal VF-assigned ranges. Debug-only validation means invalid release arguments are not fully guarded in production builds.

## Test/Build Signals
Includes `tests/xe_guc_id_mgr_test.c` when built with Xe KUnit support. KUnit tests cover invalid init limits, reserve failures, exhaustion, high-end range behavior, release, and reuse.
