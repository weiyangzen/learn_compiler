# Research: sources/linux/tools/testing/selftests/damon/Makefile

## Purpose
Builds DAMON helper binaries and registers DAMON functionality and regression selftests.

## Important APIs/Data Structures
Declares TEST_GEN_FILES access_memory and access_memory_even, TEST_FILES _damon_sysfs.py/drgn_dump_damon_status.py/_common.sh, TEST_PROGS for sysfs and DAMOS tests, and EXTRA_CLEAN for __pycache__.

## Control Flow
lib.mk compiles helper C programs and runs Python/shell test programs, with shared Python and shell helpers staged as test files.

## Dependencies
Depends on DAMON sysfs support, Python 3, shell, optional drgn for internal-state checks, and generated access_memory helpers.

## Integration Points
Exposes DAMON admin sysfs, DAMOS quota, tried-region, reclaim, lru_sort, and regression tests to kselftest.

## Risks
Many tests require root and active DAMON modules; missing helper staging breaks Python imports and subprocess calls.

## Test/Build Signals
Successful build produces access_memory/access_memory_even and makes all listed scripts available to kselftest.
