# Research: sources/linux/tools/testing/selftests/bpf/progs/test_usdt.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_usdt.c` tests USDT argument extraction, cookie handling, and user-space probe attachment behavior. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `usdt0` (`usdt`), `usdt3` (`usdt//proc/self/exe:test:usdt3`), `BPF_USDT` (`usdt//proc/self/exe:test:usdt12`), `usdt_sib` (`usdt`), `usdt_executed` (`usdt`).
- types `pt_regs`.
- globals `my_pid`, `usdt0_called`, `usdt0_cookie`, `usdt0_arg_cnt`, `usdt0_arg_ret`, `usdt0_arg_size`, `usdt3_called`, `usdt3_cookie`, `usdt3_arg_cnt`, `usdt3_arg_rets`, `usdt3_args`, `usdt3_arg_sizes`, `usdt12_called`, `usdt12_cookie`, and 10 more.

## Control Flow
The executable BPF entry points are `usdt0` in `usdt`, `usdt3` in `usdt//proc/self/exe:test:usdt3`, `BPF_USDT` in `usdt//proc/self/exe:test:usdt12`, `usdt_sib` in `usdt`, `usdt_executed` in `usdt`. Control is event-driven from tracing/probe attachment sections and primarily records arguments, cookies, return values, or counters for user-space assertions. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `bpf/bpf_helpers.h`, `bpf/usdt.bpf.h`; local selftest headers `vmlinux.h`; BPF helpers or kfunc-style calls `bpf_for`, `bpf_get_current_pid_tgid`, `bpf_get_prandom_u32`, `bpf_usdt_arg`, `bpf_usdt_arg_cnt`, `bpf_usdt_arg_size`, `bpf_usdt_cookie`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; global variables provide a skeleton-visible result channel for assertions.

## Risks
Main risks are verifier rejection from imprecise bounds, helper availability changes, or harness expectations drifting from recorded globals/maps.

## Test and Build Signals
build should emit executable BPF sections for 5 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.
