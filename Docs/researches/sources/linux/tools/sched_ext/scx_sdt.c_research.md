# Research: sources/linux/tools/sched_ext/scx_sdt.c

## Purpose

`scx_sdt.c` is the userspace loader and monitor for the arena-backed `scx_sdt` sched_ext example. It attaches the BPF scheduler, handles termination/restart, and prints scheduler and allocator counters once per second.

## Important APIs/Data Structures

`struct scx_sdt` is the generated libbpf skeleton type from `scx_sdt.bpf.skel.h`. `SCX_OPS_OPEN()`, `SCX_OPS_LOAD()`, and `SCX_OPS_ATTACH()` manage the BPF skeleton and sched_ext struct-ops registration. `UEI_EXITED()`, `UEI_REPORT()`, and `UEI_ECODE_RESTART()` consume exit state recorded by the BPF side. `libbpf_print_fn()` gates libbpf debug output behind `-v`.

## Control Flow

`main()` installs signal handlers, opens the BPF skeleton, parses `-v` and `-h`, loads the scheduler, and attaches it. The monitoring loop runs until a signal or BPF exit, printing BSS scheduling counters and allocator counters. On exit it destroys the link, reports UEI status, destroys the skeleton, and restarts if the exit code requests it.

## Dependencies

The file depends on libbpf, `scx/common.h`, generated skeleton headers, and shared `scx_sdt.h` definitions. It expects the BPF object to expose BSS fields named by the printed counters.

## Integration Points

This is the command-line entry point for `scx_sdt.bpf.c`. It integrates with sched_ext through the common SCX loader macros and with user-facing observability through stdout counter dumps. Signal handlers map `SIGINT` and `SIGTERM` to graceful detach.

## Risks

If generated skeleton field names drift from the BPF program, this loader fails at build time. The loop assumes BSS reads are enough for monitoring and performs no consistency checks across allocation counters. Restart logic reuses command-line parsing after resetting `optind`, so future options must remain restart-safe.

## Test/Build Signals

Build success requires generated skeleton availability and libbpf headers. Runtime success is visible as repeated stats output, clean detach on signal, and UEI reports without fatal scheduler errors. `-v` enables libbpf diagnostics for load or verifier failures.
