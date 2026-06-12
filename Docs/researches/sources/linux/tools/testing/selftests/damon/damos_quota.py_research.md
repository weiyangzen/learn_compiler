# Research: sources/linux/tools/testing/selftests/damon/damos_quota.py

## Purpose
Validates that DAMOS byte quotas cap tried bytes and increment quota-exceed statistics.

## Important APIs/Data Structures
Uses access_memory, _damon_sysfs DamosQuota, DamosAccessPattern, update_schemes_tried_bytes(), update_schemes_stats(), tried_bytes, and stats.qt_exceeds.

## Control Flow
The test runs a two-region workload, configures a 1 MiB quota with 100 ms reset interval, repeatedly samples tried bytes and stats, then ensures no sample exceeds the quota and quota-exceed accounting is not lower than expected.

## Dependencies
Requires DAMOS quota sysfs files, access_memory, root, and stable sampling while the target process runs.

## Integration Points
Exercises DAMOS quota control through _damon_sysfs.py and the generated workload helper.

## Risks
Quota behavior and stats are timing-sensitive; the local variables wss_collected and nr_quota_exceeds are updated only during the target lifetime.

## Test/Build Signals
Exit 0 means quota bounds and accounting expectations held; failures print collected samples or exceed-count mismatch.
