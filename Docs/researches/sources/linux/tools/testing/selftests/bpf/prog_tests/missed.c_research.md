# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/missed.c

## Purpose
Tests missed-count accounting for kprobe and tracepoint recursion scenarios. It verifies both perf-event kprobe missed counts and per-program recursion miss stats.

## Important APIs/data structures
Uses `missed_kprobe.skel.h`, `missed_kprobe_recursion.skel.h`, `missed_tp_recursion.skel.h`, `bpf_link_get_info_by_fd`, `bpf_prog_get_info_by_fd`, and `bpf_prog_info.recursion_misses`.

## Control flow
Each subtest loads and attaches its skeleton, runs a trigger program via `bpf_prog_test_run_opts`, and inspects either link info or program info. The perf-kprobe case expects `info.perf_event.kprobe.missed == 1`. The recursion cases check specific programs have zero, one, or at least one recursion miss depending on their attachment layering.

## Dependencies
Requires kprobe, kprobe.multi/fprobe, tracepoint, BPF program info support, and companion skeletons.

## Integration points
Validates kernel accounting paths for missed BPF executions caused by recursion protection.

## Risks
The expected counts depend on detailed kernel recursion behavior. Changes in kprobe/fprobe recursion policy will affect assertions.

## Test/build signals
Passing signals are successful trigger program runs and exact or minimum missed-count values for the selected links/programs.
