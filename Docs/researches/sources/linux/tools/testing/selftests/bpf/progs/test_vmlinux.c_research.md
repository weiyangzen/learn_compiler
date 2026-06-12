# Research: sources/linux/tools/testing/selftests/bpf/progs/test_vmlinux.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_vmlinux.c` checks BTF/vmlinux type availability by compiling BPF code that references kernel types directly. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `handle__tp` (`tp/syscalls/sys_enter_nanosleep`), `handle__raw_tp` (`raw_tp/sys_enter`), `handle__tp_btf` (`tp_btf/sys_enter`), `BPF_KPROBE` (`kprobe/hrtimer_start_range_ns`), `handle__fentry` (`fentry/hrtimer_start_range_ns`).
- types `syscall_trace_enter`, `__kernel_timespec`, `pt_regs`, `hrtimer`, `hrtimer_mode`.
- helpers/subprograms `BPF_PROG`.
- globals `tp_called`, `raw_tp_called`, `tp_btf_called`, `kprobe_called`, `fentry_called`, `_license`.
- macros/constants `MY_TV_NSEC`.

## Control Flow
The executable BPF entry points are `handle__tp` in `tp/syscalls/sys_enter_nanosleep`, `handle__raw_tp` in `raw_tp/sys_enter`, `handle__tp_btf` in `tp_btf/sys_enter`, `BPF_KPROBE` in `kprobe/hrtimer_start_range_ns`, `handle__fentry` in `fentry/hrtimer_start_range_ns`. The section program performs bounded field access and records result state through globals or maps for the selftest harness. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `asm/unistd.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`, `bpf/bpf_core_read.h`; local selftest headers `vmlinux.h`; BPF helpers or kfunc-style calls `bpf_probe_read_user`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; global variables provide a skeleton-visible result channel for assertions.

## Risks
Main risks are verifier rejection from imprecise bounds, helper availability changes, or harness expectations drifting from recorded globals/maps.

## Test and Build Signals
build should emit executable BPF sections for 5 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.
