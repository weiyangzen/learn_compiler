# Research: sources/linux/tools/perf/util/affinity.c

## Purpose

Optimizes perf event setup by temporarily setting process CPU affinity to target CPUs and restoring original affinity afterward.

## Important APIs/Data Structures

Implements `affinity__setup`, `affinity__set`, `affinity__cleanup`, and `cpu_map__set_affinity`. `struct affinity` stores original CPU mask, temporary sched mask, and whether affinity changed.

## Control Flow

Setup calculates a mask size large enough for kernel affinity, saves current affinity, allocates a temporary mask, and clears it. `affinity__set` ignores invalid CPUs, sets a single CPU bit, calls `sched_setaffinity`, and clears the bit. Cleanup restores original affinity only if changed and frees masks. `cpu_map__set_affinity` builds a mask from a perf CPU map and applies it.

## Dependencies

Uses GNU CPU affinity APIs, Linux bitmap helpers, perf CPU map utilities, zalloc, and `cpu__max_cpu`.

## Integration Points

Used around `perf_event_open` setup to reduce cross-CPU IPI overhead, and by code that wants to bind to a whole perf CPU map.

## Risks

Affinity calls intentionally ignore errors in optimization paths, so failures are silent. Mask size calculation must cover all possible CPUs. Cleanup must be called to restore original affinity after successful setup.

## Test/Build Signals

Run on systems with multiple CPUs, cpusets, isolated/offline CPUs, and `cpu == -1`. Check original affinity restoration with `sched_getaffinity`.
