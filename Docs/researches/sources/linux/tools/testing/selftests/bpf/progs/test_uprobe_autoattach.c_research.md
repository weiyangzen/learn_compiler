# Research: sources/linux/tools/testing/selftests/bpf/progs/test_uprobe_autoattach.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_uprobe_autoattach.c` tests libbpf auto-attachment of uprobes and uretprobes plus user-space probe targets. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `handle_uprobe_noautoattach` (`uprobe`), `BPF_UPROBE` (`uprobe//proc/self/exe:autoattach_trigger_func`), `BPF_URETPROBE` (`uretprobe//proc/self/exe:autoattach_trigger_func`), `BPF_UPROBE` (`uprobe/libc.so.6:fopen`), `BPF_URETPROBE` (`uretprobe/libc.so.6:fopen`).
- types `pt_regs`.
- globals `uprobe_byname_parm1`, `uprobe_byname_ran`, `uretprobe_byname_rc`, `uretprobe_byname_ret`, `uretprobe_byname_ran`, `uprobe_byname2_parm1`, `uprobe_byname2_ran`, `uretprobe_byname2_rc`, `uretprobe_byname2_ran`, `test_pid`, `a`, `_license`.

## Control Flow
The executable BPF entry points are `handle_uprobe_noautoattach` in `uprobe`, `BPF_UPROBE` in `uprobe//proc/self/exe:autoattach_trigger_func`, `BPF_URETPROBE` in `uretprobe//proc/self/exe:autoattach_trigger_func`, `BPF_UPROBE` in `uprobe/libc.so.6:fopen`, `BPF_URETPROBE` in `uretprobe/libc.so.6:fopen`. Control is event-driven from tracing/probe attachment sections and primarily records arguments, cookies, return values, or counters for user-space assertions. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `bpf/bpf_core_read.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`; local selftest headers `vmlinux.h`, `bpf_misc.h`; BPF helpers or kfunc-style calls `bpf_get_current_pid_tgid`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; global variables provide a skeleton-visible result channel for assertions.

## Risks
Main risks are verifier rejection from imprecise bounds, helper availability changes, or harness expectations drifting from recorded globals/maps.

## Test and Build Signals
build should emit executable BPF sections for 5 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.
