# Research: sources/linux/samples/bpf/cpustat_kern.c

## Purpose
Implements BPF tracepoint programs that estimate per-CPU idle-state and frequency-state residency durations.

## Important APIs/Data Structures
Defines `MAX_CPU`, `MAX_PSTATE_ENTRIES`, `MAX_CSTATE_ENTRIES`, `cpu_opps`, array maps `my_map`, `cstate_duration`, and `pstate_duration`, plus tracepoint context `struct cpu_args`.

## Control Flow
`bpf_prog1` handles `power/cpu_idle`, updates cstate timestamp/index, records pstate duration on idle entry and cstate duration on idle exit. `bpf_prog2` handles `power/cpu_frequency`, updates pstate timestamp/index and records previous pstate duration when CPU is not idle.

## Dependencies
Depends on power tracepoint formats, BPF helpers (`bpf_map_lookup_elem`, `bpf_ktime_get_ns`), atomic adds, and architecture/platform assumptions matching Hikey CPU states and OPP frequencies.

## Integration Points
Loaded by `cpustat_user.c`, which reads `cstate_duration` and `pstate_duration`. The object is built by the BPF sample Makefile and attached through libbpf tracepoint auto-attach.

## Risks
Hard-coded CPU count and OPP table make results platform-specific. The guard `ctx->cpu_id > MAX_CPU` allows `cpu_id == MAX_CPU`, which would index beyond the intended CPU slots. Frequency injection assumptions may not hold on all systems.

## Test/Build Signals
Compilation to `cpustat_kern.o` and successful tracepoint attachment are build/runtime signals. Meaningful output requires `power/cpu_idle` and `power/cpu_frequency` tracepoints firing.
