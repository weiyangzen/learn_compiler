# Research: sources/linux/mm/damon/tests/sysfs-kunit.h

## Purpose
This header contains conditional KUnit tests for DAMON sysfs conversion behavior, compiled when `CONFIG_DAMON_SYSFS_KUNIT_TEST` is enabled.

## Important APIs/Data Structures
- `nr_damon_targets()` counts targets in a `struct damon_ctx`.
- `__damon_sysfs_test_get_any_pid()` finds a usable live PID for pid-target tests.
- `damon_sysfs_test_add_targets()` builds `struct damon_sysfs_targets` and `struct damon_sysfs_target` objects and calls `damon_sysfs_add_targets()`.
- The KUnit suite is named `damon-sysfs`.

## Control Flow
The main test allocates one sysfs target wrapper, assigns a live PID, creates an empty regions container, and creates a new DAMON context. It calls `damon_sysfs_add_targets()` once and expects one target, then changes the sysfs target PID and calls the function again, expecting a second target to be appended.

## Dependencies
The header depends on KUnit, DAMON sysfs internals, PID lookup, DAMON context allocation, and sysfs target/regions allocation helpers from `sysfs.c`.

## Integration Points
It is included by `sysfs.c`, giving it access to static sysfs conversion helpers. It verifies part of the path used when sysfs context input is converted into a runtime `damon_ctx`.

## Risks
The test relies on finding live PIDs in fixed numeric ranges. If none are present, the helper returns `-1`, which can reduce the realism of PID lookup behavior. Coverage is narrow: it checks target addition count, not full sysfs hierarchy creation, command handling, schemes, or running DAMON workers.

## Test/Build Signals
The direct signal is a passing KUnit suite named `damon-sysfs` under `CONFIG_DAMON_SYSFS_KUNIT_TEST`. Compile success confirms that sysfs target conversion internals remain available to the included test.
