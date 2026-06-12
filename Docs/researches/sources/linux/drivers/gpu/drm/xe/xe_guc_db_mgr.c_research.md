# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_db_mgr.c

## Purpose
Implements the GuC doorbell ID manager for Xe. It tracks doorbell IDs with a bitmap, supports single-ID allocation for submission code, contiguous range allocation for SR-IOV PF provisioning, and debug printing of used and free ranges.

## Important APIs/Data Structures
- `xe_guc_db_mgr_init()` initializes `struct xe_guc_db_mgr` with a bitmap sized either to `GUC_NUM_DOORBELLS` or an explicit VF-provided count.
- `xe_guc_db_mgr_reserve_id_locked()` and `xe_guc_db_mgr_release_id_locked()` operate under the GuC submission lock for normal submission paths.
- `xe_guc_db_mgr_reserve_range()` and `xe_guc_db_mgr_release_range()` take the lock internally and reserve contiguous chunks for PF-to-VF resource assignment.
- `xe_guc_db_mgr_print()` reports available and reserved bit ranges through `struct drm_printer`.

## Control Flow
Initialization validates the requested count, allocates a zeroed bitmap, stores the count, and registers `__fini_dbm()` with DRM managed cleanup. Allocation funnels through `dbm_reserve_chunk_locked()`, which optionally enforces a spare-count policy, finds the first zero area, and sets the range. Release funnels through `dbm_release_chunk_locked()`, which checks state in debug builds and clears the bitmap range. Cleanup reports any leaked reservations before freeing the bitmap.

## Dependencies
Uses Linux bitmap helpers, `mutex`, DRM managed cleanup, GuC register constants for `GUC_NUM_DOORBELLS`, and Xe helpers for assertions, GT/device lookup, and logging. It relies on `guc->submission_state.lock` as the synchronization domain.

## Integration Points
The manager is embedded in `struct xe_guc` as `guc->dbm`. Submission code uses the locked single-ID API while already holding the submission lock. SR-IOV PF code uses range reservation to allocate exclusive VF doorbell slices while preserving PF spare capacity. Debugfs or diagnostic code can call the printer.

## Risks
Callers of the locked APIs must already hold the submission lock; misuse can race with PF range operations. Range release assumes the requested range is valid and allocated, with full validation only in debug builds. Fragmentation can make large contiguous reservations fail even when total free IDs would be sufficient.

## Test/Build Signals
The file includes `tests/xe_guc_db_mgr_test.c` when `CONFIG_DRM_XE_KUNIT_TEST` is built in. KUnit coverage is the main direct signal for allocation edge cases, exhaustion, release/reuse, spare enforcement, and cleanup invariants.
