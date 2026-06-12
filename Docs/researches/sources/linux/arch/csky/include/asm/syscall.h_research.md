# Research: sources/linux/arch/csky/include/asm/syscall.h

## Purpose
This header defines architecture-local constants, inline helpers, declarations, and ABI contracts needed by other files in the assigned subtree. Its main surface area is exposed through __ASM_SYSCALL_H. The header comment states: SPDX-License-Identifier: GPL-2.0.

## Important APIs/Data Structures
Key named items: syscall_get_nr, syscall_set_nr, syscall_rollback, syscall_get_error, syscall_get_return_value, syscall_set_return_value, syscall_get_arguments, syscall_set_arguments. Structures or typed state: task_struct, pt_regs. Notable macros/constants: __ASM_SYSCALL_H. Direct header dependencies start with: linux/sched.h, linux/err.h, abi/regdef.h, uapi/linux/audit.h.

## Control Flow
Control flow is compile-time only: preprocessor guards, conditional macros, and inline helpers shape how including translation units behave at compile time or during very small call sites.

## Dependencies
The file directly includes linux/sched.h, linux/err.h, abi/regdef.h, uapi/linux/audit.h, tying it to architecture register definitions, generic kernel helpers, or generated headers. Header consumers inherit its assumptions transitively, so any macro layout or constant mismatch can propagate widely through the architecture build.

## Integration Points
The header sits in the middle of the architecture include graph and is meant to be pulled indirectly by kernel core code as well as directly by arch-specific .c/.S files.

## Risks
Because headers are widely reused, a wrong constant or inline semantic change would fan out into many callers at compile time.

## Test/Build Signals
Headers are validated indirectly when including translation units compile cleanly across the relevant ABI and CPU configurations.
