# Research: sources/linux/samples/ftrace/ftrace-direct-modify.c

## Purpose

ftrace direct sample showing live replacement of a direct trampoline attached to `schedule()` from one direct function to another.

## Important APIs and Data Structures

Defines `my_direct_func1()`, `my_direct_func2()`, two architecture trampolines, `modify_ftrace_direct()`, `register_ftrace_direct()`, `unregister_ftrace_direct()`, a kthread, and `struct ftrace_ops direct`.

## Control Flow

Init filters to `schedule`, registers the initial trampoline, and starts a kthread. The thread sleeps and alternates `my_tramp` between two trampoline addresses with `modify_ftrace_direct()`, causing subsequent hits to call alternating direct functions. Exit stops the thread and unregisters the active trampoline.

## Dependencies

Depends on ftrace direct modify support, scheduler symbol tracing, kthread APIs, and correct per-architecture trampoline assembly.

## Integration Points

Built by `CONFIG_SAMPLE_FTRACE_DIRECT`; demonstrates runtime retargeting of an ftrace direct hook.

## Risks

The active trampoline variable must match the registered state at unload; modifying a hook on a hot scheduler function can expose race or ABI bugs; trace_printk in scheduler paths is noisy.

## Test and Build Signals

Build with direct ftrace support. Runtime signals are alternating trace messages, no errors from `modify_ftrace_direct()`, and clean kthread stop/unregister.
