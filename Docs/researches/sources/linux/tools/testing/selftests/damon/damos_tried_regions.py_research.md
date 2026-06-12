# Research: sources/linux/tools/testing/selftests/damon/damos_tried_regions.py

## Purpose
Checks that DAMOS tried-region collection reports a plausible number of regions for a workload with 14 allocated regions.

## Important APIs/Data Structures
Uses access_memory_even, _damon_sysfs Damos(action='stat'), update_schemes_tried_regions(), and Damos.tried_regions.

## Control Flow
The script starts the even-access workload, samples tried-region counts until more than ten samples are collected, sorts them, and requires the median-like fifth sample to be at least 14.

## Dependencies
Requires DAMON tried_regions sysfs support, access_memory_even, root, and Python 3.

## Integration Points
Regression/functional coverage for DAMOS tried-region materialization through the shared sysfs helper.

## Risks
Sampling is timing-sensitive; the failure path attempts to join integers directly, which would itself need conversion if reached.

## Test/Build Signals
Prints the 50th percentile region count and exits 1 if the expected region count is not met.
