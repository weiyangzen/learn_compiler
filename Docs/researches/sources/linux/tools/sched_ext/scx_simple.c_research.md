# Research: sources/linux/tools/sched_ext/scx_simple.c

## Purpose

`scx_simple.c` is the userspace loader and monitor for the `scx_simple` sched_ext BPF example. It selects FIFO versus weighted-vtime mode, attaches the scheduler, prints enqueue counters, and handles restart/exit.

## Important APIs/Data Structures

`struct scx_simple` is the generated skeleton type. `read_stats()` folds the BPF per-CPU `stats` map into two global totals. `SCX_OPS_OPEN()`, `SCX_OPS_LOAD()`, and `SCX_OPS_ATTACH()` manage the sched_ext lifecycle. `UEI_EXITED()`, `UEI_REPORT()`, and `UEI_ECODE_RESTART()` handle BPF exit state.

## Control Flow

The loader sets libbpf logging, installs signal handlers, opens the skeleton, parses `-f`, `-v`, and `-h`, then loads and attaches `simple_ops`. The main loop reads stats once per second and prints local/global enqueue counts until a signal or UEI exit. Cleanup destroys the link and skeleton; restart requests jump back to skeleton open and option parsing.

## Dependencies

The file depends on libbpf, `scx/common.h`, `bpf_map_lookup_elem()`, CPU count discovery through libbpf, and the generated `scx_simple.bpf.skel.h`. It uses standard signal, getopt, and stdio APIs.

## Integration Points

It is paired directly with `scx_simple.bpf.c`; userspace writes `skel->rodata->fifo_sched`, reads `skel->maps.stats`, and reports `uei`. It provides the CLI exposed by the sched_ext tools Makefile.

## Risks

The variable-length `cnts[2][nr_cpus]` stack allocation scales with CPU count and could be large on extreme systems. Map lookup failures are silently skipped in stats aggregation. Restart behavior depends on resetting `optind` before reparsing options.

## Test/Build Signals

A successful run prints `local=... global=...` once per second. `-v` exposes libbpf diagnostics for load failures. `-f` verifies rodata option plumbing. Clean signal handling should detach the scheduler and print UEI status.
