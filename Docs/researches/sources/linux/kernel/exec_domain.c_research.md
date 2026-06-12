# Research: sources/linux/kernel/exec_domain.c

## Purpose
This file provides minimal execution-domain/personality support. It exposes the current personality through the `personality` syscall and, when procfs is enabled, reports the built-in Linux execution domain.

## Important APIs and Data Structures
The important API is `SYSCALL_DEFINE1(personality)`, which reads `current->personality` and optionally updates it with `set_personality()`. With `CONFIG_PROC_FS`, `execdomains_proc_show()` emits the fixed Linux domain line and `proc_execdomains_init()` creates `/proc/execdomains`.

## Control Flow
At module initialization time under procfs, `proc_create_single()` registers the `execdomains` proc entry. The syscall stores the old personality, treats `0xffffffff` as a query-only value, calls `set_personality()` for any other argument, and returns the old value.

## Dependencies
The file depends on task state, personality helpers, syscall infrastructure, module initialization, and optional procfs/seq_file support. It includes legacy execution-domain headers but this implementation only exposes the Linux domain.

## Integration Points
User space interacts through the `personality(2)` syscall and `/proc/execdomains`. Process execution and ABI behavior integrate indirectly through the `current->personality` field that other kernel paths consult.

## Risks
The syscall accepts the new personality value as an unsigned integer and relies on `set_personality()` for policy and side effects. The proc output is fixed to `0-0 Linux [kernel]`, so it does not enumerate dynamically registered domains in this source snapshot.

## Test and Build Signals
Build signals include successful compilation with and without `CONFIG_PROC_FS`. Runtime checks are simple: `personality(0xffffffff)` returns the old value without changing it, setting a value returns the previous value, and `/proc/execdomains` exists only when procfs support is enabled.
