# Research: sources/linux/tools/testing/selftests/damon/sysfs_update_schemes_tried_regions_wss_estimation.py

## Purpose
Tests DAMON tried-bytes working-set-size estimation accuracy across increasing region sizes.

## Important APIs/Data Structures
Uses access_memory repeat mode, _damon_sysfs DamosAccessPattern, update_schemes_tried_bytes(), Kdamonds.stop(), and percentile checks.

## Control Flow
For each region size from 10 MiB up to 160 MiB, the script samples up to 40 tried_bytes values, sorts them, checks 50th and 75th percentile error is within 20 percent of the expected region size, and exits on the first passing size.

## Dependencies
Requires DAMON sysfs, root, access_memory, Python 3, and enough memory for up to two 160 MiB regions.

## Integration Points
Registered as a DAMON regression/functionality test for tried-region WSS estimation.

## Risks
The test is sensitive to TLB coverage, system load, and sampling timing; it intentionally scales working set size to avoid TLB-induced false negatives.

## Test/Build Signals
Exit 0 means at least one tested size met the acceptable error rate; exit 1 prints percentile errors and samples for failing sizes.
