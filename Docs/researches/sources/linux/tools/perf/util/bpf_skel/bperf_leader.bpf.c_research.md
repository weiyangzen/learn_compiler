# Research: sources/linux/tools/perf/util/bpf_skel/bperf_leader.bpf.c

## Purpose
Shared bperf leader program that reads a hardware perf event on context switches and publishes per-CPU deltas for follower programs.

## Important APIs/data structures
- `events` is a perf-event-array map with preserved elements.
- `prev_readings` stores previous per-CPU event values.
- `diff_readings` stores the latest per-CPU delta.
- Program `on_switch` runs on raw `sched_switch` tracepoints.

## Control flow
On each sched_switch, the program reads the current CPU's perf event value, computes counter/enabled/running deltas versus `prev_readings`, writes `diff_readings`, and updates the previous snapshot.

## Dependencies
Requires perf event fds installed by userspace and raw tracepoint attachment. Follower programs rely on its symbol name `on_switch` for fexit attachment.

## Integration points
`bpf_counter.c` pins/reuses leader state through a shared attr map, installs perf event fds, and test-runs the program before reading.

## Risks
Any failure to read the perf event silently drops that trigger. Deltas only reflect trigger points and explicit test-runs, so userspace synchronization is required for fresh reads.

## Test/build signals
Successful leader load/attach and event fd population are required before followers can report nonzero counters.
