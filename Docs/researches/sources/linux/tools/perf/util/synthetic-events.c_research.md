# Research: sources/linux/tools/perf/util/synthetic-events.c

## Purpose
Synthesizes perf records that were not directly emitted by the kernel or need to be reconstructed for perf.data/pipe consumers: comm, fork, namespaces, mmap/mmap2, cgroups, modules, kernel maps, thread/cpu maps, attrs, event updates, build IDs, samples, stat records, header features, and schedstat records.

## Important APIs/data structures
Exports the functions declared in `synthetic-events.h`, including `perf_tool__process_synth_event`, task/thread synthesis, mmap synthesis, cgroup/module/kernel map synthesis, CPU/thread map records, stat records, attr/feature records, build-id records, sample/id-sample packing, pipe synthesis, `parse_synth_opt`, and schedstat synthesis.

Important local structures include `perf_event__synthesize_modules_maps_cb_args`, `synthesize_threads_arg`, `synthesize_cpu_map_data`, and parser helpers around `struct io` and `io_dir`.

## Control flow
Most functions allocate or reuse a `union perf_event`, fill the record-specific payload and header size, append optional ID header bytes, then dispatch through `process` or `perf_tool__process_synth_event`. Task synthesis reads `/proc/<pid>/task`, status files, namespace symlinks, and maps files; it can parallelize process scanning with pthread workers. Mmap synthesis parses `/proc/.../maps`, filters executable or requested data mappings, normalizes anonymous/hugetlb entries, optionally reads build IDs, and emits `PERF_RECORD_MMAP2`.

Metadata synthesis emits attrs first, then extra updates for units/scales/cpus/names, id indexes, CPU/thread maps, stat config/count/round events, feature records, and pipe-specific tracing data. Sample synthesis computes exact payload size from sample type bits and copies fields in kernel sample layout order. Schedstat synthesis parses `/proc/schedstat` versions 15-17 and emits CPU/domain records.

## Dependencies
Depends on many perf util modules: cgroup, data, debug, DSO, event, evlist/evsel, machine, map, branch, memswap, namespaces, session, stat, symbol, target, time-utils, procfs/fs/io helpers, thread/cpu maps, kallsyms, and Linux perf_event/mman/bitops APIs. Optional paths depend on file handles and libtraceevent.

## Integration points
Used by perf record/report/stat/session code to seed analysis with process, map, symbol, counter, and header context. It bridges live `/proc` state into perf event streams and uses `symbol_conf.no_buildid_mmap2` to choose mmap record variants.

## Risks
The code races with process exit and changing maps; many failures are intentionally ignored for individual tasks. `/proc` parsing has timeout behavior and can emit truncated map records. Sample packing must stay exactly aligned with perf sample ABI. The shown source has a few suspicious duplicated statements and one overwritten `err` in stat-event synthesis after `perf_event__synthesize_extra_attr`, which should be reviewed against intended error propagation.

## Test/build signals
Tests should cover task synthesis for pid and CPU targets, map parsing including anonymous and hugetlb mappings, build-id mmap2 on/off, namespace and cgroup optional builds, CPU map encodings, id index chunking, sample size/packing for every sample bit, stat event synthesis, pipe feature synthesis, schedstat versions 15-17, and process-exit races.
