# Research: sources/linux/tools/testing/selftests/damon/sysfs_memcg_path_leak.sh

## Purpose
Regression test for leaks when repeatedly writing DAMOS filter memcg_path.

## Important APIs/Data Structures
Uses DAMON admin sysfs to create kdamond/context/scheme/filter nodes, writes memcg_path 128 times, triggers /sys/kernel/debug/kmemleak scan, and reads kmemleak output.

## Control Flow
After root, DAMON sysfs, and kmemleak checks, the script creates one filter directory, repeatedly writes a fixed string into memcg_path, scans kmemleak, and fails if any report remains.

## Dependencies
Requires root, DAMON admin sysfs, debugfs kmemleak enabled and mounted, and writable filter memcg_path.

## Integration Points
Registered as a DAMON regression test and targets memory-management cleanup in sysfs write handling.

## Risks
It does not source _common.sh but uses ksft_skip without defining it locally, so skip exit code depends on environment. Kmemleak can report unrelated leaks and cause false failures.

## Test/Build Signals
Exit 0 means kmemleak output is empty after scan; exit 1 prints the report.
