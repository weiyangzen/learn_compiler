# Research: sources/linux/samples/ftrace/ftrace-direct-multi-modify.c

## Purpose

ftrace direct-multi sample showing runtime modification between two trampolines for a multi-function ftrace direct hook.

## Important APIs and Data Structures

Defines two `my_direct_func*()` callbacks, two trampolines, `register_ftrace_direct_multi()`, `modify_ftrace_direct_multi()`, `unregister_ftrace_direct_multi()`, a kthread toggler, and a filtered `struct ftrace_ops`.

## Control Flow

Init configures a multi-function filter, registers the first trampoline, and starts a thread. The thread periodically swaps the registered direct trampoline between `my_tramp1` and `my_tramp2`. Exit stops the thread and unregisters the current trampoline.

## Dependencies

Depends on ftrace direct-multi modify support, architecture-specific assembly, kthreads, trace buffers, and stable target symbols.

## Integration Points

Built by `CONFIG_SAMPLE_FTRACE_DIRECT_MULTI`; demonstrates dynamic retargeting for a multi-function direct hook.

## Risks

Unload must use the currently active trampoline address; incorrect IP recovery or register preservation can corrupt traced functions; toggling active hooks exercises race-prone ftrace update paths.

## Test and Build Signals

Build with direct-multi support. Runtime signals include alternating `my direct func1/2` trace output with IPs and no warnings during modify/unload.
