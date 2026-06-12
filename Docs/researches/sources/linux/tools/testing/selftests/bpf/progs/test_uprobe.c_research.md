# Research: sources/linux/tools/testing/selftests/bpf/progs/test_uprobe.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_uprobe.c` records uprobe and uretprobe execution state for user-space probe selftests. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `BPF_UPROBE` (`uprobe/./liburandom_read.so:urandlib_api_sameoffset`), `BPF_UPROBE` (`uprobe/./liburandom_read.so:urandlib_api_sameoffset@LIBURANDOM_READ_1.0.0`), `BPF_URETPROBE` (`uretprobe/./liburandom_read.so:urandlib_api_sameoffset@@LIBURANDOM_READ_2.0.0`), `BPF_UPROBE` (`uprobe`), `BPF_UPROBE` (`uprobe`), `BPF_UPROBE` (`uprobe`).
- types `pt_regs`.
- globals `test1_result`, `test2_result`, `test3_result`, `test4_result`.

## Control Flow
The executable BPF entry points are `BPF_UPROBE` in `uprobe/./liburandom_read.so:urandlib_api_sameoffset`, `BPF_UPROBE` in `uprobe/./liburandom_read.so:urandlib_api_sameoffset@LIBURANDOM_READ_1.0.0`, `BPF_URETPROBE` in `uretprobe/./liburandom_read.so:urandlib_api_sameoffset@@LIBURANDOM_READ_2.0.0`, `BPF_UPROBE` in `uprobe`, `BPF_UPROBE` in `uprobe`, `BPF_UPROBE` in `uprobe`. Control is event-driven from tracing/probe attachment sections and primarily records arguments, cookies, return values, or counters for user-space assertions. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`; local selftest headers `vmlinux.h`; BPF helpers or kfunc-style calls `bpf_get_current_pid_tgid`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; global variables provide a skeleton-visible result channel for assertions.

## Risks
Main risks are verifier rejection from imprecise bounds, helper availability changes, or harness expectations drifting from recorded globals/maps.

## Test and Build Signals
build should emit executable BPF sections for 6 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects.
