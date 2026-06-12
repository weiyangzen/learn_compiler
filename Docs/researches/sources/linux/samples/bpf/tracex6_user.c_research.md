# Research: sources/linux/samples/bpf/tracex6_user.c

## Purpose
- User-space test harness for perf event array tracing, checking that BPF output and map updates work across CPUs.

## Important APIs/Data Structures
- `check_on_cpu()` pins work to a CPU and validates perf event behavior.
- `test_perf_event_array()` populates the perf event array and exercises events.
- `test_bpf_perf_event()` configures perf attributes and runs array tests.
- `main()` loads/attaches the BPF object, obtains map fds, and drives validation.

## Control Flow
- The program opens perf events per CPU, writes fds into the BPF perf event array, triggers map operations, and checks observed counters.
- It iterates CPUs according to possible/online CPU information and uses a very large sample period to control event behavior.

## Dependencies
- Depends on libbpf, perf_event_open support, CPU affinity, and the map layout in `tracex6.bpf.c`.
- Requires permissions for perf events and kprobe attachments.

## Integration Points
- User-space companion to `tracex6.bpf.c`.
- Exercises BPF map operations as both test stimulus and traced kernel activity.

## Risks
- Perf permissions and CPU hotplug/affinity restrictions can cause environment-specific failures.
- The test observes internal BPF map functions, so kernel refactors can break attachment.

## Test/Build Signals
- Passing signal is no assertion or error exit after per-CPU checks.
- Failures show as perf open, map update, attach, or validation diagnostics.
