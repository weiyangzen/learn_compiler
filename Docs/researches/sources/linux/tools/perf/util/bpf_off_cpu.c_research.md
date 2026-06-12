# Research: sources/linux/tools/perf/util/bpf_off_cpu.c

## Purpose
Sets up BPF off-CPU profiling for `perf record` and serializes collected off-CPU time as perf sample records.

## Important APIs/data structures
- Global `off_cpu_bpf *skel` owns the BPF program.
- `struct off_cpu_key` matches the BPF map key: pid, tgid, stack id, sleep state, and cgroup id.
- `union off_cpu_data` is a temporary synthetic `PERF_RECORD_SAMPLE` buffer.
- Main APIs are `off_cpu_prepare` and `off_cpu_write`; hook callbacks are `off_cpu_start` and `off_cpu_finish`.

## Control flow
Prepare adds a `bpf-output` event, opens the skeleton, sizes CPU/task/cgroup filters from target and record options, checks sched_switch BTF signature, loads and attaches the skeleton, populates filters, sets threshold, and registers record start/end hooks. Start updates workload filters and the BPF perf-event-array output map, then enables collection. Write disables collection, iterates aggregated `off_cpu` map entries, reads stack traces, formats raw data/cgroup/sample fields according to the evsel sample type, and writes records to the perf data file.

## Dependencies
Depends on perf evlist/session/record hooks, target/cgroup/thread/cpu utilities, BTF, generated `off_cpu.skel.h`, and BPF maps `off_cpu`, `stacks`, and `offcpu_output`.

## Integration points
Integrates into `perf record` through `perf_hooks__set_hook("record_start"/"record_end")` and a synthetic `OFFCPU_EVENT` bpf-output evsel. Later perf report can consume the written raw samples.

## Risks
Sample type support is restricted to `OFFCPU_SAMPLE_TYPES`. Kernel sched_switch tracepoint signatures vary and require BTF detection. Task and cgroup filters can miss workload changes unless hook updates are correct. Stack output is limited by `MAX_STACKS` and the static raw buffer.

## Test/build signals
Signals include event parse failure, skeleton load/attach failure, BTF debug output, hook registration failure, unsupported sample type errors, and perf data write errors.
