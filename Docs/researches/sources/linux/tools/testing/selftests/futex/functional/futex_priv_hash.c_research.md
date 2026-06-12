# Research: sources/linux/tools/testing/selftests/futex/functional/futex_priv_hash.c

## Purpose
Tests private futex hash bucket sizing and PR_FUTEX_HASH controls.

## Important APIs/Data Structures
Defines fallback `PR_FUTEX_HASH` constants, wrappers for set/get slots, global PI mutex, barriers, and thread arrays.

## Control Flow
Verifies initial slot state, automatic initialization after thread creation, optional auto-increase on systems with more than 16 CPUs, manual slot sizes, invalid sizes, disabling private hash via global hash request, and continued behavior under threaded mutex contention.

## Dependencies
Requires pthreads, PI mutex support, `prctl(PR_FUTEX_HASH)`, and kselftest harness.

## Integration Points
Built and run by functional runner to cover newer futex private hash tuning.

## Risks
Auto-resize timing depends on RCU grace periods and CPU count; retry logic uses timed mutex operations to provoke futex activity.

## Test/Build Signals
Harness result lines report get/set, auto-create, auto-increase/skip, invalid slot, and global-hash behavior.
