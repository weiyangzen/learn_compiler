# Research: sources/linux/arch/csky/include/asm/ptrace.h

## Purpose
This header defines architecture-local constants, inline helpers, declarations, and ABI contracts needed by other files in the assigned subtree. Its main surface area is exposed through __ASM_CSKY_PTRACE_H, PS_S, USR_BKPT, arch_has_single_step, current_pt_regs, user_stack_pointer. The header comment states: SPDX-License-Identifier: GPL-2.0.

## Important APIs/Data Structures
Key named items: instruction_pointer_set, in_syscall, forget_syscall, regs_return_value, regs_set_return_value, kernel_stack_pointer, frame_pointer, frame_pointer_set. Structures or typed state: pt_regs. Notable macros/constants: __ASM_CSKY_PTRACE_H, PS_S, USR_BKPT, arch_has_single_step, current_pt_regs, user_stack_pointer, user_mode, instruction_pointer. External interfaces referenced or declared: regs_query_register_offset, regs_get_kernel_stack_nth. Direct header dependencies start with: uapi/asm/ptrace.h, asm/traps.h, linux/types.h, linux/compiler.h.

## Control Flow
Control flow is compile-time only: preprocessor guards, conditional macros, and inline helpers shape how including translation units behave at compile time or during very small call sites.

## Dependencies
The file directly includes uapi/asm/ptrace.h, asm/traps.h, linux/types.h, linux/compiler.h, tying it to architecture register definitions, generic kernel helpers, or generated headers. It also relies on externally provided symbols such as regs_query_register_offset, regs_get_kernel_stack_nth. Header consumers inherit its assumptions transitively, so any macro layout or constant mismatch can propagate widely through the architecture build.

## Integration Points
The header sits in the middle of the architecture include graph and is meant to be pulled indirectly by kernel core code as well as directly by arch-specific .c/.S files.

## Risks
Because headers are widely reused, a wrong constant or inline semantic change would fan out into many callers at compile time.

## Test/Build Signals
Headers are validated indirectly when including translation units compile cleanly across the relevant ABI and CPU configurations.
