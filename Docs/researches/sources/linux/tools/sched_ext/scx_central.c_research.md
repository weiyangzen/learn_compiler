# Research: sources/linux/tools/sched_ext/scx_central.c

## Purpose
This userspace loader configures and runs the `scx_central` BPF scheduler. It exposes CLI options for slice length, central CPU selection, and libbpf verbosity, then reports scheduler counters once per second.

## Important APIs/Data Structures
It uses the generated `struct scx_central` skeleton, `SCX_OPS_OPEN/LOAD/ATTACH`, `RESIZE_ARRAY()`, `UEI_EXITED()`, and `UEI_REPORT()`. The loader writes `rodata->central_cpu`, `rodata->nr_cpu_ids`, and `rodata->slice_ns`.

## Control Flow
`main()` installs signal handlers, opens the skeleton, initializes defaults, parses options, validates the central CPU, resizes per-CPU arrays, loads and attaches struct_ops, then loops until a signal or UEI exit. After detach and report, it restarts if the exit code requests restart.

## Dependencies
It depends on libbpf, generated skeleton headers, `scx/common.h`, possible CPU count discovery through `libbpf_num_possible_cpus()`, and the BPF scheduler object built by the Makefile.

## Integration Points
It integrates with `scx_central.bpf.c` through rodata, bss counters, data arrays, UEI, and the `central_ops` struct_ops map.

## Risks
The loader uses `assert()` for CPU count sanity, so release builds with `NDEBUG` would skip those checks. Invalid central CPU values are handled before load. Restart flow reuses command-line parsing by resetting `optind`.

## Test/Build Signals
Successful execution prints `[SEQ N]` blocks with total/local/queued/lost, timer/dispatch/mismatch/retry, and overflow counters. A warning is printed if BPF timer CPU pinning is unavailable.
