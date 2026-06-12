# Research: sources/linux/tools/testing/selftests/bpf/progs/uprobe_multi_usdt.c

## Purpose
This small program validates USDT attachment through the multi-uprobe infrastructure. It counts invocations of a USDT probe.

## Important APIs and Data Structures
The global `count` is the observable result. The `usdt0` program is placed in the `usdt` section and receives `struct pt_regs *`.

## Control Flow
Each USDT event increments `count` and returns zero. There is no filtering or map state.

## Dependencies
The source depends on `vmlinux.h`, `bpf_helpers.h`, and `bpf/usdt.bpf.h`.

## Integration Points
Userspace attaches the USDT section to a target provider/probe, triggers the probe, and reads `count`.

## Risks
USDT probe resolution depends on target binary notes and correct attach metadata supplied by userspace.

## Test/Build Signals
Successful attach and a positive `count` after triggering are the primary signals.
