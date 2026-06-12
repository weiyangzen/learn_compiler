# Research: sources/linux/arch/nios2/include/asm/syscall.h

## Purpose
This header provides syscall argument and restart helpers for the Nios II port, typically as inline helpers, ABI definitions, or compile-time constants.

## Important APIs/Data Structures
- Primary callable routines include `syscall_get_nr`, `syscall_set_nr`, `syscall_rollback`, `syscall_get_error`, `syscall_get_return_value`, `syscall_set_return_value`.
- Important macros and constants include `__ASM_NIOS2_SYSCALL_H__`.
- The file is built around dependencies from `<uapi/linux/audit.h>`, `<linux/err.h>`, `<linux/sched.h>`.

## Control Flow
- The source is organized around `syscall_get_nr`, `syscall_set_nr`, `syscall_rollback`, `syscall_get_error`, `syscall_get_return_value`, `syscall_set_return_value`, which appear in the order callers or boot paths consume them.

## Dependencies
- Direct include dependencies are `<uapi/linux/audit.h>`, `<linux/err.h>`, `<linux/sched.h>`.

## Integration Points
- It feeds the trap, syscall, and process-management paths in `sources/linux/arch/nios2/kernel/`, including `entry.S`, `ptrace.c`, `signal.c`, and `traps.c`.

## Risks
- This code sits on exception, syscall, or context-switch paths, so ABI drift or saved-register mistakes can break every user/kernel transition on the architecture.
- Because this code is architecture-local, many regressions show up only when booting or running the target port rather than in generic host-side tests.

## Test/Build Signals
- Link-time visibility of routines like `syscall_get_nr`, `syscall_set_nr`, `syscall_rollback`, `syscall_get_error`, `syscall_get_return_value`, `syscall_set_return_value` is a direct build signal for this file.
- The practical verification path is that the architecture subtree builds cleanly and the surrounding subsystem behaves normally at boot or under basic kernel exercise.
