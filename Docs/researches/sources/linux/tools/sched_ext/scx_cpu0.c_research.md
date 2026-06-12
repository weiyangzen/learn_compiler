# Research: sources/linux/tools/sched_ext/scx_cpu0.c

## Purpose
This userspace loader starts the CPU0 sched_ext sample and reports how often tasks were queued locally versus to the CPU0 DSQ.

## Important APIs/Data Structures
It uses `struct scx_cpu0` skeleton APIs, `SCX_OPS_OPEN/LOAD/ATTACH`, `UEI_EXITED()`, `UEI_REPORT()`, and a `read_stats()` helper that sums a percpu `stats` BPF map across possible CPUs.

## Control Flow
`main()` sets libbpf logging, installs termination handlers, opens the scheduler skeleton, fills `rodata->nr_cpus`, parses `-v` and `-h`, loads and attaches the scheduler, then polls until signal or UEI exit. It detaches, reports exit info, destroys the skeleton, and restarts if the exit code requests it.

## Dependencies
It depends on libbpf, generated `scx_cpu0.bpf.skel.h`, BPF map lookup syscalls, and `scx/common.h`.

## Integration Points
It integrates directly with `scx_cpu0.bpf.c` through `rodata->nr_cpus`, `maps.stats`, and `cpu0_ops`.

## Risks
`read_stats()` uses a variable-length stack array sized by possible CPUs, which can be large. Failed map lookups for a stat index are silently skipped. The scheduler itself can intentionally cause system stress.

## Test/Build Signals
Successful runtime output is `local=N cpu0=M` once per second. UEI output reports scheduler exits, and `-v` enables libbpf debug output.
