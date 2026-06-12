# Research: sources/linux/arch/arc/kernel/process.c

## Purpose
Implements ARC task startup, TLS syscalls, user cmpxchg emulation for old cores, idle entry, and architecture-specific fork state copying.

## Important APIs/Data Structures
- The file is mostly build or ABI metadata rather than a function-heavy implementation unit.

## Control Flow
The file exposes TLS getters/setters, emulates user cmpxchg with fault retry on cores lacking LL/SC, enters low-power idle with ISA-specific sleep instructions, builds the child kernel stack and saved register image in `copy_thread()`, and initializes user entry registers in `start_thread()`.

## Dependencies
- Includes: <linux/errno.h>, <linux/module.h>, <linux/sched.h>, <linux/sched/task.h>, <linux/sched/task_stack.h>, <linux/mm.h>, <linux/fs.h>, <linux/unistd.h>

## Integration Points
Used by generic fork/clone/exec code, scheduler idle paths, and ARC-specific syscall tables.

## Risks
The child stack layout built here must match entry/return assembly and `processor.h` access macros. TLS and cmpxchg semantics also have userspace-visible consequences.

## Test/Build Signals
Exercised by fork/clone, exec, idle, and the ARC-specific TLS/cmpxchg syscalls.
