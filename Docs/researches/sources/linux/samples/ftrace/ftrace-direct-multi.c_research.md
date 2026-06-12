# Research: sources/linux/samples/ftrace/ftrace-direct-multi.c

## Purpose

ftrace direct-multi sample that attaches one trampoline to multiple kernel functions and passes the hit instruction pointer to the direct function.

## Important APIs and Data Structures

Uses `register_ftrace_direct_multi()`, `unregister_ftrace_direct_multi()`, `ftrace_set_filter_ip()` for multiple targets, `struct ftrace_ops direct`, and architecture-specific trampolines that recover/pass IP.

## Control Flow

Init adds multiple function IPs to the ftrace filter, then registers one direct trampoline. On any matching function call, the trampoline calls `my_direct_func(ip)`, which trace-prints the hit symbol address. Exit unregisters the multi hook.

## Dependencies

Depends on ftrace direct-multi support, target kernel symbols such as scheduler/mm functions, and architecture logic for recovering the original IP.

## Integration Points

Built by `CONFIG_SAMPLE_FTRACE_DIRECT_MULTI`; demonstrates using one direct hook for several call sites.

## Risks

Each architecture handles the probed IP differently; filtering the wrong targets can break registration or create too much trace traffic; multi-direct hooks share one trampoline and must preserve all touched arguments.

## Test and Build Signals

Build with direct-multi enabled. Runtime signal is trace output showing IP values from each filtered function and successful unregister.
