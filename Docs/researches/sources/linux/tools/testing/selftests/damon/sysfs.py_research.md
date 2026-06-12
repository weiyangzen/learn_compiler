# Research: sources/linux/tools/testing/selftests/damon/sysfs.py

## Purpose
Verifies that DAMON sysfs configuration commits are reflected in live in-kernel DAMON structures.

## Important APIs/Data Structures
Uses _damon_sysfs objects, drgn_dump_damon_status.py, JSON comparison helpers, assert_*_committed functions for attrs, targets, schemes, quota goals, watermarks, filters, migration destinations, and obsolete targets.

## Control Flow
The test starts a minimal kdamond, dumps internal state with drgn, commits a detailed context and checks every field, commits a minimal context online, then tests marking one target obsolete while monitoring shell processes.

## Dependencies
Requires DAMON sysfs, root, drgn, kernel debug info, Python 3, and subprocess shell targets.

## Integration Points
Provides deep integration coverage between _damon_sysfs.py writes and kernel DAMON internals as exposed through drgn.

## Risks
Highly coupled to internal struct layout and enum numeric values. drgn absence is treated as failure rather than skip in this script.

## Test/Build Signals
Exit 0 means all assert_* comparisons passed; failures print unexpected field dumps in JSON.
