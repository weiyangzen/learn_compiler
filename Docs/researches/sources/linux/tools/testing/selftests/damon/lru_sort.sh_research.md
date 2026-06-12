# Research: sources/linux/tools/testing/selftests/damon/lru_sort.sh

## Purpose
Smoke-tests the damon_lru_sort module parameter by enabling and disabling it and observing kdamond creation.

## Important APIs/Data Structures
Uses _common.sh check_dependencies, /sys/module/damon_lru_sort/parameters/enabled, pgrep kdamond, and shell writes of Y/N.

## Control Flow
After root and feature checks, it skips if another kdamond is already running, writes Y, expects exactly one kdamond, writes N, and expects zero kdamonds.

## Dependencies
Requires root, DAMON_LRU_SORT built with an enabled parameter, pgrep, and no preexisting kdamond.

## Integration Points
Registered as a DAMON TEST_PROG and shares the same module-toggle pattern as reclaim.sh.

## Risks
Fails or skips based on global kdamond state; enabling LRU sort changes live kernel reclaim behavior during the test.

## Test/Build Signals
Exit 0 means kdamond count matched on/off expectations; exit 4 covers missing support or preexisting kdamond; exit 1 indicates enable/disable malfunction.
