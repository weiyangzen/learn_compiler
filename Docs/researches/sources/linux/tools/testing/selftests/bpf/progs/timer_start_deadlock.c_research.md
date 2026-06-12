# Research: sources/linux/tools/testing/selftests/bpf/progs/timer_start_deadlock.c

## Purpose
This program probes for deadlock-prone interactions between `bpf_timer_start` and kernel hrtimer start tracing. It ensures a BPF program can start a timer while another tracing hook observes `hrtimer_start` without causing lock recursion problems.

## Important APIs and Data Structures
`struct elem` contains a `struct bpf_timer`, and `timer_map` is an array map that stores one such value. `CLOCK_MONOTONIC` selects the timer clock. Helpers used are `bpf_map_lookup_elem`, `bpf_timer_init`, `bpf_timer_set_callback`, and `bpf_timer_start`.

## Control Flow
The `syscall` program `start_timer` looks up the map value, initializes the timer, installs `timer_cb`, and starts it. The `tp_btf/hrtimer_start` program is invoked by the kernel hrtimer start path and itself looks up the same timer-bearing map value. The timer callback is intentionally minimal.

## Dependencies
The file uses `vmlinux.h` for `struct hrtimer` and `enum hrtimer_mode`, plus BPF helper and tracing headers. It requires BTF tracepoint attachment to `hrtimer_start`.

## Integration Points
Userspace triggers the `syscall` program and relies on the tracepoint program being attached to the hrtimer path. The shared `timer_map` is the integration surface between the two attached programs.

## Risks
The test is sensitive to kernel timer internals and locking behavior. A deadlock regression may appear as a hung selftest rather than a clean verifier error.

## Test/Build Signals
Successful load, successful timer start, and no hang are the primary signals. Build errors usually point to missing BTF names for hrtimer types or unavailable timer helpers.
