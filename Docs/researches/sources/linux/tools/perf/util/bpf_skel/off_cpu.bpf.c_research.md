# Research: sources/linux/tools/perf/util/bpf_skel/off_cpu.bpf.c

## Purpose
BPF program for off-CPU profiling. It records when user tasks are scheduled out in sleep states, then accounts elapsed off-CPU time when they are scheduled back in.

## Important APIs/data structures
- `tstamp` task storage holds timestamp, sleep state, stack id, and copied user stack.
- `stacks` stores stack traces; `off_cpu` aggregates below-threshold durations by key.
- `offcpu_output` and `offcpu_payload` support direct perf output for samples above a threshold.
- Filter maps cover CPU, task, and cgroup selection.

## Control flow
`sched_switch` records a timestamp and user stack for the previous task when filters and state match, then checks the next task for a stored timestamp. If elapsed time exceeds the threshold it emits a raw sample payload; otherwise it aggregates into the `off_cpu` hash. `task_newtask` extends TGID filters to newly forked processes when needed.

## Dependencies
Uses BTF tracepoints, task storage, stack helpers, cgroup layout CO-RE reads, and rodata set by `bpf_off_cpu.c`.

## Integration points
Userspace configures filters, sets the output perf-event-array fds, and later reads `off_cpu`/`stacks` or consumes direct bpf-output samples.

## Risks
Kernel threads and non-sleep states are excluded. Stack collection can fail or truncate at `MAX_STACKS`. Threshold choice changes whether data is emitted directly or aggregated. cgroup v1/v2 layout handling depends on CO-RE.

## Test/build signals
Validate with a workload that sleeps predictably and compare emitted/aggregated durations. Build requires task storage and BTF tracepoint support.
