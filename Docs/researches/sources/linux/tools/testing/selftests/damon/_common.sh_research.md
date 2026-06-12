# Research: sources/linux/tools/testing/selftests/damon/_common.sh

## Purpose
Provides the minimal shell prerequisite helper shared by DAMON shell tests.

## Important APIs/Data Structures
Defines check_dependencies(), which checks EUID and exits with $ksft_skip if not root.

## Control Flow
Callers set ksft_skip, source this file, and invoke check_dependencies before touching DAMON sysfs or module parameters.

## Dependencies
Requires bash and a caller-defined ksft_skip variable.

## Integration Points
Sourced by sysfs.sh, reclaim.sh, lru_sort.sh, and sysfs_update_removed_scheme_dir.sh.

## Risks
It checks only root, not DAMON availability; callers must still validate specific sysfs/module paths.

## Test/Build Signals
Outputs Run as root and exits with skip code when EUID is nonzero.
