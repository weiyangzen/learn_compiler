# Research: sources/linux/tools/sched_ext/scx_flatcg.c

## Purpose
This userspace loader runs the flattened-cgroup BPF scheduler and periodically reports CPU utilization plus scheduler statistics.

## Important APIs/Data Structures
It uses `struct scx_flatcg` skeleton APIs, `SCX_OPS_OPEN/LOAD/ATTACH`, `UEI_*` macros, `read_cpu_util()`, and `fcg_read_stats()`. Shared stat indices and `FCG_NR_STATS` come from `scx_flatcg.h`.

## Control Flow
`main()` opens the skeleton, sets `nr_cpus` and default slice, parses slice/report interval/dump/FIFO/verbose options, loads and attaches, then loops. Each interval reads `/proc/stat`, accumulates percpu BPF stats, computes interval deltas, prints grouped counters, and sleeps with `nanosleep()`. On exit it detaches, reports UEI, destroys the skeleton, and restarts when requested.

## Dependencies
It depends on libbpf, generated skeleton headers, `/proc/stat`, `scx/common.h`, and the BPF object implementing `flatcg_ops`.

## Integration Points
It writes BPF rodata `nr_cpus`, `cgrp_slice_ns`, and `fifo_sched`, and reads `data->hweight_gen` plus the `stats` map defined by `scx_flatcg.bpf.c`.

## Risks
The `-d` option sets `dump_cgrps` and prints it, but the observed source does not otherwise use it. CPU utilization parsing assumes the first `/proc/stat` line format and idle field position.

## Test/Build Signals
Successful output starts with slice/interval settings and then `[SEQ ... cpu=... hweight_gen=...]` blocks. Counters grouped under `HWT`, `ENQ`, `CNS`, `PNC`, and `BAD` are the primary runtime health signals.
