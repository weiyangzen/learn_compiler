# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_sysfs_anti_rb.c

## Purpose
Exposes anti-rollback SVN state and commit control through a `qat_svn` sysfs group when hardware anti-rollback support is active.

## Important APIs/Data Structures
Internal attributes are `enforced_min`, `active`, `permanent_min`, and write-only `commit`; public lifecycle helpers are `adf_sysfs_start_arb` and `adf_sysfs_stop_arb`.

## Control Flow
Show handlers query a specific SVN class through `adf_anti_rb_query`. The commit store handler only accepts a true boolean and then calls `adf_anti_rb_commit`. Start checks hardware support, creates the sysfs group, and sets a bookkeeping flag; stop removes the group and resets retry tracking.

## Dependencies
Depends on the anti-rollback subsystem (`adf_anti_rb_query`, `adf_anti_rb_commit`) and hardware anti-RB metadata inside `GET_ANTI_RB_DATA(accel_dev)`.

## Integration Points
Started and stopped from the main device lifecycle in `adf_init.c`.

## Risks
Commit is security-sensitive because it can permanently advance rollback policy. The code intentionally narrows accepted writes, but it still relies on the underlying anti-RB implementation for authorization and persistence correctness.

## Test/Build Signals
Presence of `qat_svn` attributes only on supported devices and accurate SVN values are the key signals.
