# Research: sources/linux/arch/alpha/include/asm/syscall.h

## Purpose
Provides Alpha architecture declarations, inline helpers, or constants from `syscall.h` for in-kernel consumers.

## Important APIs/Data Structures
- Key callable entry points: `syscall_get_arch, syscall_get_return_value, syscall_get_nr, syscall_set_nr, syscall_get_arguments, syscall_set_arguments, syscall_set_return_value, syscall_rollback`.
- Important data structures: `pt_regs`.
- Important macros/constants: `_ASM_ALPHA_SYSCALL_H`.

## Control Flow
- Mostly header-driven control flow: callers enter through inline helpers such as `syscall_get_arch, syscall_get_return_value, syscall_get_nr, syscall_set_nr` and the logic expands at compile time.
- Macro definitions such as `_ASM_ALPHA_SYSCALL_H` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Includes `uapi/linux/audit.h`.
- Includes `linux/audit.h`.
- Includes `linux/sched.h`.
- Includes `linux/types.h`.
- Includes `asm/ptrace.h`.

## Integration Points
- Integrated through Alpha kernel code that includes this header, plus generic subsystems expecting arch hooks or constants.

## Risks
- Much of the behavior is compile-time encoded in macros such as `_ASM_ALPHA_SYSCALL_H`, so misuse tends to fail indirectly in callers rather than locally.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
