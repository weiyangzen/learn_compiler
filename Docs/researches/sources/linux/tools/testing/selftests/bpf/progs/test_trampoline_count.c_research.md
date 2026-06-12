# Research: sources/linux/tools/testing/selftests/bpf/progs/test_trampoline_count.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_trampoline_count.c` counts BPF trampoline invocations to validate fentry/fexit attachment and detachment accounting. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `fentry_test` (`fentry/bpf_testmod_trampoline_count_test`), `fmod_ret_test` (`fmod_ret/bpf_testmod_trampoline_count_test`), `fexit_test` (`fexit/bpf_testmod_trampoline_count_test`).
- helpers/subprograms `BPF_PROG`.
- globals `_license`.

## Control Flow
The executable BPF entry points are `fentry_test` in `fentry/bpf_testmod_trampoline_count_test`, `fmod_ret_test` in `fmod_ret/bpf_testmod_trampoline_count_test`, `fexit_test` in `fexit/bpf_testmod_trampoline_count_test`. Control is event-driven from tracing/probe attachment sections and primarily records arguments, cookies, return values, or counters for user-space assertions.

## Dependencies
This file depends on kernel/libbpf/system headers `linux/bpf.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above.

## Risks
Main risks are verifier rejection from imprecise bounds, helper availability changes, or harness expectations drifting from recorded globals/maps.

## Test and Build Signals
build should emit executable BPF sections for 3 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.
