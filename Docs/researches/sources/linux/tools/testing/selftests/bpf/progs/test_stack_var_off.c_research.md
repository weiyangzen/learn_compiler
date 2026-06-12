# Research: sources/linux/tools/testing/selftests/bpf/progs/test_stack_var_off.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_stack_var_off.c` checks verifier handling of stack accesses whose offsets are derived from bounded variables. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `probe` (`tracepoint/syscalls/sys_enter_nanosleep`).
- globals `probe_res`, `input`, `test_pid`, `_license`.

## Control Flow
The executable BPF entry points are `probe` in `tracepoint/syscalls/sys_enter_nanosleep`. The section program performs bounded field access and records result state through globals or maps for the selftest harness. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `linux/bpf.h`, `bpf/bpf_helpers.h`; BPF helpers or kfunc-style calls `bpf_get_current_pid_tgid`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; global variables provide a skeleton-visible result channel for assertions.

## Risks
Main risks are verifier rejection from imprecise bounds, helper availability changes, or harness expectations drifting from recorded globals/maps.

## Test and Build Signals
build should emit executable BPF sections for 1 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.
