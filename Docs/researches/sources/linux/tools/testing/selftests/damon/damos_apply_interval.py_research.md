# Research: sources/linux/tools/testing/selftests/damon/damos_apply_interval.py

## Purpose
Checks that a DAMOS scheme with a 10 ms apply interval is tried much more frequently than a scheme using the default aggregation interval.

## Important APIs/Data Structures
Uses access_memory, _damon_sysfs DamosAccessPattern, Damos apply_interval_us, update_schemes_stats(), and DamosStats.nr_tried.

## Control Flow
The test runs a process accessing two regions, configures two similar schemes with different apply intervals, waits until the process exits while updating stats, then requires the fast scheme's nr_tried count to be at least nine times the default scheme's count.

## Dependencies
Requires access_memory, DAMON sysfs scheme stats, root permission, and timing behavior close to the configured intervals.

## Integration Points
Covers DAMOS apply interval semantics through the shared Python sysfs model.

## Risks
The ratio threshold is timing-sensitive and may fail on heavily loaded systems if stats updates or DAMON scheduling are delayed.

## Test/Build Signals
Exit 0 means both schemes were tried and the ratio passed; exit 1 prints the observed nr_tried ratio on failure.
