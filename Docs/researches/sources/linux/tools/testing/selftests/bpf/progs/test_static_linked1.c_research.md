# Research: sources/linux/tools/testing/selftests/bpf/progs/test_static_linked1.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_static_linked1.c` participates in static linking selftests by defining BPF globals and subprograms that are linked with companion objects. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `handler1` (`raw_tp/sys_enter`), `unnamed_section` (`version`).
- helpers/subprograms `subprog`.
- globals `static_var2`, `var1`, `rovar1`, `LICENSE`.

## Control Flow
The executable BPF entry points are `handler1` in `raw_tp/sys_enter`, `unnamed_section` in `version`. Control intentionally crosses BPF subprogram and object-linking boundaries so the verifier, linker, and skeleton generation paths observe the call graph and symbol visibility.

## Dependencies
This file depends on kernel/libbpf/system headers `linux/bpf.h`, `bpf/bpf_helpers.h`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; global variables provide a skeleton-visible result channel for assertions.

## Risks
Main risks are verifier rejection from imprecise bounds, helper availability changes, or harness expectations drifting from recorded globals/maps.

## Test and Build Signals
build should emit executable BPF sections for 2 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.
