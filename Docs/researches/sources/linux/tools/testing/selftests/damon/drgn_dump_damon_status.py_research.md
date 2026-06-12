# Research: sources/linux/tools/testing/selftests/damon/drgn_dump_damon_status.py

## Purpose
Uses drgn to inspect a running kdamond's in-kernel DAMON context and dump it as JSON.

## Important APIs/Data Structures
Defines converters for damon_ctx, damon_target, damon_region, damos, quotas, goals, filters, watermarks, migration destinations, and attributes using drgn list_for_each_entry(), cast(), find_task(), and kernel struct fields.

## Control Flow
The script opens a drgn program, finds the kdamond task by pid, retrieves worker_private data as struct damon_ctx, recursively converts nested DAMON lists and fields to Python dictionaries, and writes JSON to stdout or a file.

## Dependencies
Requires drgn, kernel debug type information sufficient for DAMON structs, permission to inspect the live kernel, and a valid kdamond pid.

## Integration Points
Called by DAMON Python tests such as sysfs.py and sysfs_no_op_commit_break.py to verify that sysfs writes reached internal kernel state.

## Risks
Tightly coupled to kernel struct names and fields; typos in mapping keys such as hugeapge_size/nohugeapge can hide or mismatch newer DAMON filter/action names.

## Test/Build Signals
Exit 0 with valid JSON is success; caller treats drgn failures or JSON load failures as test failures.
