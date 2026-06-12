# Research: sources/linux/tools/testing/selftests/bpf/progs/timer_mim_reject.c

## Purpose
This selftest is the negative companion for map-in-map BPF timer behavior. It tries to initialize and start timers in a way that should be rejected or fail at runtime when a timer-bearing value belongs to an inner map reached through an outer map entry that does not match the intended usage.

## Important APIs and Data Structures
It mirrors `timer_mim.c` with `struct hmap_elem`, an inner hash map, and an outer array map, but defines both `ARRAY_KEY` and `ARRAY_KEY2` to exercise a rejected path. It uses timer helpers and map helpers: `bpf_map_lookup_elem`, `bpf_map_update_elem`, `bpf_timer_init`, `bpf_timer_set_callback`, and `bpf_timer_start`. Global `err`, `ok`, and `cnt` expose observed results.

## Control Flow
The `fentry/bpf_fentry_test1` program looks up an inner map, creates or finds a hash element, initializes its timer, assigns a callback, and attempts to start it. The callback increments the value counter. The program records helper return codes through the global counters.

## Dependencies
The source depends on BPF timer support, map-in-map support, and fentry tracing declarations from `bpf_tracing.h`.

## Integration Points
It integrates with the userspace BPF timer selftest that expects this object to demonstrate the rejected case. The globals provide a compact result channel to the test harness.

## Risks
The exact failure mode depends on verifier and timer semantics, so changes to timer ownership rules may require updating expected userspace assertions.

## Test/Build Signals
Correct behavior is not merely compilation; the important signal is that the selftest observes rejection or failure along the intended timer path rather than reporting `ok`.
