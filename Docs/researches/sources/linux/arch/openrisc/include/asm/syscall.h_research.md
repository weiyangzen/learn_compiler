# Research: sources/linux/arch/openrisc/include/asm/syscall.h

## Purpose
Implements the generic Linux syscall-introspection hooks for OpenRISC so tracing, seccomp, audit, and restart paths can read and rewrite syscall state from `struct pt_regs`.

## Important APIs/Data Structures
- functions: `syscall_get_nr`, `syscall_set_nr`, `syscall_rollback`, `syscall_get_error`, `syscall_get_return_value`, `syscall_set_return_value`, `syscall_get_arguments`, `syscall_set_arguments`
- data structures/types: `struct task_struct`, `struct pt_regs`
- macros/constants: `__ASM_OPENRISC_SYSCALL_H__`

## Control Flow
The header mostly establishes compile-time contracts first, then exposes inline helpers and declarations such as syscall_get_nr, syscall_set_nr, syscall_rollback, syscall_get_error for later C or assembly users.

## Dependencies
- Direct includes: `uapi/linux/audit.h`, `linux/err.h`, `linux/sched.h`

## Integration Points
- Consumed by neighboring architecture code through entry points such as `syscall_get_nr`, `syscall_set_nr`, `syscall_rollback`, `syscall_get_error`, `syscall_get_return_value`.
- Included from OpenRISC C or assembly sources that need exact constants, layouts, or helper signatures.

## Risks
Headers like this are easy to treat as inert, but small constant or inline-helper changes can silently desynchronize assembly, C, and userspace assumptions.

## Test/Build Signals
Build confidence mostly comes from inclusion by the architecture sources that consume these declarations and from successful compilation of those users.
