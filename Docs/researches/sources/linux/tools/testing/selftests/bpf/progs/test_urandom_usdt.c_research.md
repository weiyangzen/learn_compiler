# Research: sources/linux/tools/testing/selftests/bpf/progs/test_urandom_usdt.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_urandom_usdt.c` attaches to urandom-related USDT or probe points to verify user-space static tracing behavior. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `BPF_USDT` (`usdt/./urandom_read:urand:read_without_sema`), `BPF_USDT` (`usdt/./urandom_read:urand:read_with_sema`), `BPF_USDT` (`usdt/./liburandom_read.so:urandlib:read_without_sema`), `BPF_USDT` (`usdt/./liburandom_read.so:urandlib:read_with_sema`).
- globals `urand_pid`, `urand_read_without_sema_call_cnt`, `urand_read_without_sema_buf_sz_sum`, `urand_read_with_sema_call_cnt`, `urand_read_with_sema_buf_sz_sum`, `urandlib_read_without_sema_call_cnt`, `urandlib_read_without_sema_buf_sz_sum`, `urandlib_read_with_sema_call_cnt`, `urandlib_read_with_sema_buf_sz_sum`, `_license`.

## Control Flow
The executable BPF entry points are `BPF_USDT` in `usdt/./urandom_read:urand:read_without_sema`, `BPF_USDT` in `usdt/./urandom_read:urand:read_with_sema`, `BPF_USDT` in `usdt/./liburandom_read.so:urandlib:read_without_sema`, `BPF_USDT` in `usdt/./liburandom_read.so:urandlib:read_with_sema`. Control is event-driven from tracing/probe attachment sections and primarily records arguments, cookies, return values, or counters for user-space assertions. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `bpf/bpf_helpers.h`, `bpf/usdt.bpf.h`; local selftest headers `vmlinux.h`; BPF helpers or kfunc-style calls `bpf_get_current_pid_tgid`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; global variables provide a skeleton-visible result channel for assertions.

## Risks
Main risks are verifier rejection from imprecise bounds, helper availability changes, or harness expectations drifting from recorded globals/maps.

## Test and Build Signals
build should emit executable BPF sections for 4 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.
