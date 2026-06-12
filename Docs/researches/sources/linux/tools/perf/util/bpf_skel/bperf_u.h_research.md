# Research: sources/linux/tools/perf/util/bpf_skel/bperf_u.h

## Purpose
Defines shared bperf user/BPF filter types and filter map values.

## Important APIs/data structures
- `enum bperf_filter_type` enumerates global, CPU, PID, and TGID filtering.
- `struct bperf_filter_value` stores the follower accumulation key and an exited flag.

## Control flow
No executable flow. Values are interpreted by userspace setup and the follower BPF program.

## Dependencies
Included by `bperf_follower.bpf.c` and userspace `bpf_counter.c`.

## Integration points
Userspace writes `struct bperf_filter_value` entries into the follower `filter` map; BPF reads them to select the `accum_readings` slot.

## Risks
Enum value drift between userspace and BPF would corrupt filtering. The exited flag is a deferred deletion mechanism and depends on follower execution after exit marking.

## Test/build signals
Compile-time shared inclusion is the main guard. Runtime tests should cover each enum mode.
