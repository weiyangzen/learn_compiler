# Research: sources/linux/tools/cgroup/iocost_monitor.py

## Purpose
`iocost_monitor.py` is a drgn script for observing blk-iocost controller state for a selected block device and its cgroups.

## Important APIs/Data Structures
Key classes are `BlkgIterator`, `IocStat`, and `IocgStat`. They traverse blkcg radix trees and cgroup children, read kernel constants such as `IOC_RUNNING` and `WEIGHT_ONE`, and format controller/cgroup metrics as table rows or JSON objects.

## Control Flow
The script parses device, cgroup regex filters, interval, and JSON mode. It checks that iocost symbols exist, locates the root `ioc_gq` and `ioc` for the device, exits early for interval zero, then repeatedly samples controller state and per-cgroup state, filters inactive or unmatched cgroups, prints output, flushes stdout, and sleeps.

## Dependencies
It depends on drgn, live kernel debug symbols/BTF sufficient for blkcg/iocost structures, Linux radix tree/list helpers, and access to kernel memory.

## Integration Points
It is an operational companion to blk-iocost and to `iocost_coef_gen.py`; one calibrates, the other observes active behavior.

## Risks
Kernel structure names and fields can change, causing drgn lookup failures. The script catches some device lookup exceptions broadly but assumes many fields exist once iocost is found. Continuous monitoring can produce large output.

## Test/Build Signals
No build step is required. Runtime validation needs `drgn` and an iocost-enabled kernel; `--interval 0` is a quick capability check, while table and `--json` modes exercise formatting.
