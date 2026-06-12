# Research: sources/linux/tools/testing/selftests/damon/sysfs.sh

## Purpose
Validates the DAMON admin sysfs directory tree, file permissions, dynamic directory creation/removal, and selected input validation.

## Important APIs/Data Structures
Defines ensure_write_succ(), ensure_write_fail(), ensure_dir(), ensure_file(), and test_* functions for ranges, filters, quotas, goals, schemes, regions, targets, monitoring attrs, contexts, and kdamonds.

## Control Flow
The script recursively writes nr_* control files to create and remove sysfs nodes, checks expected files and octal permissions, validates accepted/rejected filter type values, and confirms unsupported context counts fail.

## Dependencies
Requires root, DAMON admin sysfs at /sys/kernel/mm/damon/admin, stat, and writable DAMON sysfs controls.

## Integration Points
Registered as a DAMON functionality test and complements Python tests by checking filesystem shape and permissions directly from shell.

## Risks
It mutates global DAMON sysfs state by creating kdamonds/contexts/schemes. There are minor message/argument typos, but the main permission and existence checks remain meaningful.

## Test/Build Signals
Exit 0 means all directory and permission checks passed; exit 4 skips when DAMON sysfs is absent or non-root; exit 1 names the failed expectation.
