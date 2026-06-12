# Research: sources/linux/tools/perf/util/env.h

## Purpose

`env.h` defines `struct perf_env` and related topology/capability records used to store the host or recorded-machine environment for perf sessions.

## Important APIs and Data Structures

- Topology records: `struct cpu_topology_map`, `struct cpu_cache_level`, `struct numa_node`, `struct memory_node`, `struct hybrid_node`, `struct domain_info`, and `struct cpu_domain_map`.
- PMU records: `struct pmu_caps` and PMU mapping/capability counters in `struct perf_env`.
- `struct perf_env` stores host strings, ELF machine/flags, CPU counts, command line, topology arrays, compression metadata, NUMA/cache/memory nodes, optional BPF program/BTF RB trees, cgroup RB tree, NUMA cache, clock reference data, and architecture-specific errno formatting callback.
- API declarations cover initialization, cleanup, local readers, BPF/BTF lookup, PMU-cap lookup, branch-counter info, and x86 vendor checks.

## Control Flow

Callers initialize a `perf_env`, populate it through header reading or lazy local readers, use query helpers during recording/reporting, and finally call `perf_env__exit()` to release nested state. Optional members are compiled in only when libbpf support is enabled.

## Dependencies

The header depends on Linux integer types, RB trees, perf CPU maps, and perf's RW semaphore abstraction. It forward-declares BPF/BTF node types and `struct perf_cpu_map`.

## Integration Points

`perf_env` is shared by session, machine, event processing, PMU, topology, BPF, and reporting code. It is the environment side of perf.data metadata and the local fallback for live commands.

## Risks

The structure owns many pointers with different allocation sources, so any new field must be paired with cleanup. Some query helpers lazily mutate the object, which matters for thread safety. Optional BPF members change struct contents across build configurations.

## Test and Build Signals

Build coverage should include libbpf-enabled and disabled configurations. Runtime tests should verify init/exit cycles, recorded metadata loading, PMU capability lookup, NUMA node lookup, and CPU vendor helpers.
