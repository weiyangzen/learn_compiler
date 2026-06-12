# Research: sources/linux/samples/bpf/sampleip_user.c

## Purpose
Attaches the sample-IP BPF program to per-CPU perf software events and prints a sorted instruction-pointer frequency table.

## Important APIs/Data Structures
Uses `map_fd`, `nr_cpus`, `_text_addr`, `struct ipcount counts[MAX_IPS]`, helpers `sampling_start`, `sampling_end`, `print_ip_map`, `count_cmp`, and `int_exit`.

## Control Flow
`main` parses frequency and duration, loads kallsyms and `_text`, allocates per-CPU link storage, opens and loads `<argv0>_kern.o`, finds `do_sample` and `ip_map`, attaches perf events on all CPUs, sleeps, then destroys links and prints sorted counts.

## Dependencies
Depends on libbpf, `perf-sys.h`, `trace_helpers.h`, `perf_event_open`, kallsyms, and paired BPF object.

## Integration Points
Pairs with `sampleip_kern.c` and is built as `sampleip`.

## Risks
`sampling_end` assumes `links` is allocated and all entries are safe to destroy; cleanup can call it after partial setup. Sorting is ascending by count, which may be less useful than descending. Kallsyms permissions affect symbol resolution.

## Test/Build Signals
Successful runtime prints "Sampling at..." and a table of addresses, symbols or `(user)`, and counts. Errors identify perf setup, object load, or map lookup failures.
