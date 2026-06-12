# Research: sources/linux/samples/bpf/syscall_tp_kern.c

## Purpose
Counts open-family syscall tracepoint entry and exit events.

## Important APIs/Data Structures
Defines tracepoint context structs for `open`, `openat`, and exit events, maps `enter_open_map` and `exit_open_map`, helper `count`, and tracepoint programs for `sys_enter_open`, `sys_enter_openat`, `sys_enter_openat2`, `sys_exit_open`, `sys_exit_openat`, and `sys_exit_openat2`.

## Control Flow
Each attached tracepoint calls `count` on the relevant single-entry array map. `count` looks up key zero, increments existing value, or inserts one if absent.

## Dependencies
Depends on syscall tracepoints, `CONFIG_FTRACE_SYSCALLS`, BPF map helpers, and architecture guards for `open` tracepoints absent on aarch64.

## Integration Points
Loaded by `syscall_tp_user.c`, which opens a file to trigger events and verifies counters.

## Risks
Tracepoint context layouts are manually declared and must match kernel formats. Architectures without `open` use only `openat`/`openat2` variants.

## Test/Build Signals
Successful attach and nonzero enter/exit map counters after opening a file are the expected signals.
