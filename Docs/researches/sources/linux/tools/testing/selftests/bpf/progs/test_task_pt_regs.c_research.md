# Research: sources/linux/tools/testing/selftests/bpf/progs/test_task_pt_regs.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_task_pt_regs.c` tests task pt_regs access helpers and macros from tracing contexts. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `handle_uprobe` (`uprobe`).
- types `pt_regs`, `task_struct`.
- globals `current_regs`, `ctx_regs`, `uprobe_res`, `_license`.
- macros/constants `PT_REGS_SIZE`.

## Control Flow
The executable BPF entry points are `handle_uprobe` in `uprobe`. The section program performs bounded field access and records result state through globals or maps for the selftest harness. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`; local selftest headers `vmlinux.h`; BPF helpers or kfunc-style calls `bpf_get_current_task_btf`, `bpf_probe_read_kernel`, `bpf_task_pt_regs`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; global variables provide a skeleton-visible result channel for assertions.

## Risks
Main risks are verifier rejection from imprecise bounds, helper availability changes, or harness expectations drifting from recorded globals/maps.

## Test and Build Signals
build should emit executable BPF sections for 1 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.
