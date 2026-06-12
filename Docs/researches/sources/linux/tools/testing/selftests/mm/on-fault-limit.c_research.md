# Research: sources/linux/tools/testing/selftests/mm/on-fault-limit.c

## Purpose
This small test checks that `mlockall(MCL_ONFAULT | MCL_FUTURE)` still respects memlock limits when a later `MAP_POPULATE` mapping would fault and lock too much memory.

## Important APIs/data structures
The test uses `getrlimit(RLIMIT_MEMLOCK)`, `mlockall()`, `mmap()` with `MAP_POPULATE`, `munmap()`, `munlockall()`, and kselftest reporting. `test_limit()` attempts to map twice the hard memlock limit.

## Control flow
`main()` sets a one-result plan. If run as root, it skips because root may bypass the intended limit. Otherwise `test_limit()` enables on-fault future locking, attempts an oversized populated anonymous mapping, expects `MAP_FAILED`, and unlocks all.

## Dependencies
It depends on non-root execution for meaningful limit enforcement, `MCL_ONFAULT`, and standard rlimit behavior.

## Integration points
The file is a standalone mm selftest focused on the interaction between future lock-on-fault policy and populated mmap.

## Risks
Running as root intentionally skips coverage. Extremely large or unlimited `RLIMIT_MEMLOCK` values could make the requested mapping unrealistic. The test only checks failure, not the exact errno.

## Test/build signals
Passing signal is one kselftest result confirming the map failed while respecting mlock limits. Root execution reports one skip.
