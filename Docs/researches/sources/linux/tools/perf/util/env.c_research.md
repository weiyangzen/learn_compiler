# Research: sources/linux/tools/perf/util/env.c

## Purpose

`env.c` manages perf's captured execution environment: architecture, CPU topology, PMU mappings/capabilities, NUMA and cache metadata, BPF/BTF metadata, cgroups, command line, and convenience CPU-vendor checks. It provides lazy local readers and cleanup for the `struct perf_env` state stored in sessions and reports.

## Important APIs and Data Structures

- Lifecycle: `perf_env__init()`, `perf_env__exit()`, and `free_cpu_domain_info()`.
- Topology and identity readers: `perf_env__read_cpu_topology_map()`, `perf_env__read_cpuid()`, `perf_env__raw_arch()`, `perf_env__arch()`, `perf_env__nr_cpus_avail()`, and `perf_env__kernel_is_64_bit()`.
- PMU helpers: `perf_env__read_pmu_mappings()`, `perf_env__read_core_pmu_caps()`, `perf_env__nr_pmu_mappings()`, `perf_env__pmu_mappings()`, `perf_env__has_pmu_mapping()`, `perf_env__find_pmu_cap()`, and `perf_env__find_br_cntr_info()`.
- Optional BPF support stores BPF program info and BTF nodes in RB trees protected by `rw_semaphore`.
- CPU vendor helpers include `perf_env__is_x86_amd_cpu()`, `x86__is_amd_cpu()`, `perf_env__is_x86_intel_cpu()`, and `x86__is_intel_cpu()`.

## Control Flow

Initialization zeroes the environment, sets BPF trees and locks when enabled, and marks kernel bitness unknown. Lazy readers fill missing fields from local system calls or perf PMU scanners. Cleanup walks every owned array/tree, frees nested strings and maps, drops CPU maps, and delegates cgroup/BPF purging. PMU capability collection handles the single-core-PMU case differently from hybrid/multiple-core-PMU systems.

## Dependencies

The file depends on perf CPU maps, PMU scanning/parsing, header utilities, cgroup helpers, `strbuf`, topology readers, sys/utsname, Linux RB trees, zalloc, and optional libbpf/libtraceevent support.

## Integration Points

`struct perf_env` is attached to perf sessions and machines, informs report-side architecture normalization, drives CPU-to-NUMA/socket lookup, carries PMU mapping/capability data for recorded sessions, and lets BPF event processing resolve program/BTF metadata.

## Risks

Ownership is complex because `perf_env` owns many nested allocations and reference-counted CPU maps. PMU capability state differs between legacy `cpu_pmu_caps` and per-PMU `pmu_caps`; callers must handle both. CPU vendor helpers cache static results and can be wrong if called with different env objects in one process. Lazy local reads can fail and return default strings or zero counts.

## Test and Build Signals

Build variants should cover with and without `HAVE_LIBBPF_SUPPORT` and `HAVE_LIBTRACEEVENT`. Runtime signals include leak-free `perf_env__exit()`, correct architecture normalization, PMU mapping serialization, hybrid PMU capability lookup, NUMA map caching, and BPF/BTF lookup under concurrent perf-top access.
