# Research: sources/linux/tools/testing/selftests/bpf/progs/uretprobe_stack.c

## Purpose
This program validates user stack capture from uprobes, uretprobes, recursive calls, and USDT probes. It records captured stack traces for multiple targets.

## Important APIs and Data Structures
Global arrays such as `entry_stack1`, `exit_stack1`, `entry_stack1_recur`, `exit_stack1_recur`, `entry_stack2`, `entry_stack3`, `entry_stack4`, `exit_stack4`, and `usdt_stack` store stack IPs. Length globals record `bpf_get_stack` return values. The helper used is `bpf_get_stack`.

## Control Flow
Each uprobe or uretprobe handler captures a user stack into the corresponding global array. Recursive target handling records separate entry/exit arrays. The USDT handler captures a stack for the static tracepoint target.

## Dependencies
The source depends on `vmlinux.h`, BPF tracing macros, and USDT helper support. It requires user-stack capture support from probe contexts.

## Integration Points
Userspace attaches to named targets in `/proc/self/exe`, invokes those functions or USDT probe, then reads stack arrays and lengths for validation.

## Risks
Stack unwinding depends on user binary frame pointers, symbols, and architecture behavior. Recursion can make expected stack contents timing- and optimization-sensitive.

## Test/Build Signals
Expected signals are nonnegative stack lengths and stack arrays populated in the handlers that should have fired.
