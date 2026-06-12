# Research: sources/linux/tools/testing/selftests/damon/_damon_sysfs.py

## Purpose
Implements a Python object model for configuring and querying DAMON admin sysfs from DAMON selftests.

## Important APIs/Data Structures
Defines write_file/read_file plus classes DamosAccessPattern, DamosQuotaGoal, DamosQuota, DamosWatermarks, DamosFilter, DamosFilters, DamosDest, DamosDests, DamosStats, DamosTriedRegion, Damos, DamonTarget, IntervalsGoal, DamonAttrs, DamonCtx, Kdamond, and Kdamonds.

## Control Flow
On import it discovers the sysfs mount and DAMON admin root. Object stage() methods write their fields into nested sysfs directories; Kdamonds.start() creates kdamonds and turns them on; update methods write state commands and read stats/tried regions/effective quotas back into objects.

## Dependencies
Requires Python 3, mounted sysfs, /sys/kernel/mm/damon/admin, root permissions for writes, and DAMON sysfs files matching the expected hierarchy.

## Integration Points
Used by all DAMON Python tests to avoid duplicating sysfs path construction and command sequencing.

## Risks
Several constructor defaults use mutable objects/lists, which can share state if callers mutate them unexpectedly. The module exits with skip code at import time if sysfs or DAMON admin is unavailable.

## Test/Build Signals
Callers treat None as success and string errors as failure; successful updates populate pid, stats, tried_bytes, tried_regions, and effective_bytes fields.
