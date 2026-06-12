# Research: sources/linux/tools/perf/util/cputopo.c

## Purpose
Reads CPU, NUMA, and hybrid PMU topology from sysfs for perf display and scheduling decisions.

## Important APIs/data structures
Exports `online_topology`, `cpu_topology__new/delete`, `cpu_topology__smt_on`, `cpu_topology__core_wide`, `numa_topology__new/delete`, and `hybrid_topology__new/delete`. Main structures are declared in `cputopo.h`.

## Control flow
CPU topology allocation sizes arrays from max present CPUs, scans online CPUs, reads package/die/core sibling lists, and stores only unique strings. NUMA topology reads online node list, then node meminfo and cpulist files. Hybrid topology scans core PMUs and reads each PMU's `cpus` file.

## Dependencies
Depends on sysfs mount paths, libperf CPU maps, `cpumap.c` max CPU helpers, PMU scanning, env/debug headers, uname, and standard file I/O.

## Integration points
Used by perf stat/report code that needs socket/die/core sibling sets, SMT detection, core-wide recording checks, NUMA display, and hybrid CPU PMU mapping.

## Risks
The source contains a duplicated declaration line in `cpu_topology__new`, indicating possible local source artifact. Topology is sysfs-dependent and may fall back to older sibling filenames. `numa_topology__delete` assumes a non-null topology pointer. Partial sysfs reads abort construction.

## Test/build signals
Test on systems with and without die topology, old and new sysfs filenames, SMT on/off, partial CPU selections for core-wide checks, NUMA nodes, and hybrid PMU systems.
