# Research: sources/linux/tools/testing/selftests/bpf/progs/test_varlen.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_varlen.c` tests verifier handling of variable-length data access and bounded loops in BPF programs. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `handler64_unsigned` (`raw_tp/sys_enter`), `handler64_signed` (`raw_tp/sys_exit`), `handler32_unsigned` (`tp/raw_syscalls/sys_enter`), `handler32_signed` (`tp/raw_syscalls/sys_exit`), `handler_exit` (`tp/syscalls/sys_exit_getpid`).
- globals `buf_in1`, `buf_in2`, `test_pid`, `capture`, `payload1_len1`, `payload1_len2`, `total1`, `payload1`, `ret_bad_read`, `payload2_len1`, `payload2_len2`, `total2`, `payload2`, `payload3_len1`, and 9 more.
- macros/constants `MAX_LEN`.

## Control Flow
The executable BPF entry points are `handler64_unsigned` in `raw_tp/sys_enter`, `handler64_signed` in `raw_tp/sys_exit`, `handler32_unsigned` in `tp/raw_syscalls/sys_enter`, `handler32_signed` in `tp/raw_syscalls/sys_exit`, `handler_exit` in `tp/syscalls/sys_exit_getpid`. The section program performs bounded field access and records result state through globals or maps for the selftest harness. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`, `bpf/bpf_core_read.h`; local selftest headers `vmlinux.h`; BPF helpers or kfunc-style calls `bpf_get_current_pid_tgid`, `bpf_probe_read_kernel`, `bpf_probe_read_kernel_str`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; global variables provide a skeleton-visible result channel for assertions.

## Risks
Main risks are verifier rejection from imprecise bounds, helper availability changes, or harness expectations drifting from recorded globals/maps.

## Test and Build Signals
build should emit executable BPF sections for 5 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.
