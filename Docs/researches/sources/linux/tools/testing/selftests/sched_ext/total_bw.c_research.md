# Research: sources/linux/tools/testing/selftests/sched_ext/total_bw.c

## Purpose
Verifies scheduler `total_bw` debug values remain consistent before, during, and after loading a sched_ext scheduler.

## Important APIs/Data Structures
Defines `struct total_bw_ctx` with CPU count, baseline arrays, and a minimal scheduler skeleton. Helpers stress CPUs with pthreads, read long values from debugfs/sysfs-style files, and fetch stable total bandwidth snapshots.

## Control Flow
Setup skips if the total_bw debug interface is unavailable, captures baseline values, opens and loads the minimal scheduler. Run attaches the minimal scheduler, captures loaded values, detaches, captures unloaded values, and compares every CPU against the baseline. Cleanup destroys the skeleton and frees context.

## Dependencies
Depends on pthreads, debug filesystem paths for sched_ext bandwidth, helper file I/O, generated `minimal` skeleton, and libbpf.

## Integration Points
Registered as `total_bw`; integrates with `minimal.bpf.c` as the scheduler under test.

## Risks
Debug values can fluctuate while CPUs are hotplugged or topology changes. The test caps CPUs at `MAX_CPUS`, so very large systems are partially sampled.

## Test/Build Signals
Pass is stable equal total_bw values across baseline, loaded, and unloaded states; missing debug support returns skip.
