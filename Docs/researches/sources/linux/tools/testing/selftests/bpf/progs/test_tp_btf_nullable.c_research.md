# Research: sources/linux/tools/testing/selftests/bpf/progs/test_tp_btf_nullable.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_tp_btf_nullable.c` tests nullable BTF tracepoint arguments and verifier acceptance of guarded pointer access. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `__msg` (`tp_btf/bpf_testmod_test_nullable_bare_tp`), `handle_tp_btf_nullable_bare2` (`tp_btf/bpf_testmod_test_nullable_bare_tp`).
- types `bpf_testmod_test_read_ctx`.
- helpers/subprograms `BPF_PROG`.
- globals `_license`.

## Control Flow
The executable BPF entry points are `__msg` in `tp_btf/bpf_testmod_test_nullable_bare_tp`, `handle_tp_btf_nullable_bare2` in `tp_btf/bpf_testmod_test_nullable_bare_tp`. Control is event-driven from tracing/probe attachment sections and primarily records arguments, cookies, return values, or counters for user-space assertions.

## Dependencies
This file depends on kernel/libbpf/system headers `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`, `../test_kmods/bpf_testmod.h`; local selftest headers `vmlinux.h`, `bpf_misc.h`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above.

## Risks
Main risks are verifier rejection from imprecise bounds, helper availability changes, or harness expectations drifting from recorded globals/maps.

## Test and Build Signals
build should emit executable BPF sections for 2 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.
