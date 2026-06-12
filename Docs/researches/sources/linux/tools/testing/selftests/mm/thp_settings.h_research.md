# Research: sources/linux/tools/testing/selftests/mm/thp_settings.h

## Purpose
This header defines the shared THP settings data model and function prototypes used by mm selftests that inspect or modify Transparent Huge Page policy.

## Important APIs/data structures
It declares enums `thp_enabled`, `thp_defrag`, and `shmem_enabled`, constant `NR_ORDERS`, structs `hugepages_settings`, `khugepaged_settings`, `shmem_hugepages_settings`, and `thp_settings`. The public API includes generic file/number helpers, THP sysfs string/number helpers, full settings read/write, settings stack save/restore operations, read-ahead path configuration, supported-order queries, and availability/enabled checks.

## Control flow
The header itself has no runtime flow; it provides the contract implemented by `thp_settings.c`. Callers allocate or receive a `struct thp_settings`, fill fields or read current state, then pass it to write/push/restore helpers.

## Dependencies
It depends only on standard boolean, size, and integer types. The implementation side depends on THP sysfs and vm utility helpers, but the header keeps callers independent of those details.

## Integration points
Included by THP-oriented selftests including process prctl tests, soft-dirty hugepage coverage, split huge page tests, and THP stress tests. It standardizes how these tests refer to THP global policy, khugepaged settings, per-order THP settings, and shmem hugepage policy.

## Risks
The enum ordering must stay aligned with the string tables in `thp_settings.c`; reordering values without updating the implementation would write the wrong sysfs strings. `NR_ORDERS` bounds per-order arrays and must remain sufficient for supported kernel orders.

## Test/build signals
Build success confirms users and implementation agree on struct and prototype definitions. Runtime signals are indirect through THP tests successfully saving/restoring settings and reading supported orders.
