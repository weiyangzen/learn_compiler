# Research: sources/linux/arch/openrisc/include/asm/ptrace.h

## Purpose
Kernel-side ptrace register view for OpenRISC. It maps `struct pt_regs` slots to symbolic offsets and exposes helpers that generic ptrace, unwinding, and syscall tracing code use to inspect register state.

## Important APIs/Data Structures
- functions: `instruction_pointer`, `instruction_pointer_set`, `kernel_stack_pointer`, `regs_return_value`, `regs_get_register`
- declarations: `regs_query_register_offset`, `regs_get_kernel_stack_nth`
- data structures/types: `struct describes`, `struct pt_regs`
- macros/constants: `__ASM_OPENRISC_PTRACE_H`, `STACK_FRAME_OVERHEAD`, `MAX_REG_OFFSET`, `user_mode`, `user_stack_pointer`, `profile_pc`, `PT_SR`, `PT_SP`, `PT_GPR2`, `PT_GPR3`

## Control Flow
The header mostly establishes compile-time contracts first, then exposes inline helpers and declarations such as instruction_pointer, instruction_pointer_set, kernel_stack_pointer, regs_return_value for later C or assembly users.

## Dependencies
- Direct includes: `asm/spr_defs.h`, `uapi/asm/ptrace.h`, `linux/compiler.h`

## Integration Points
- Consumed by neighboring architecture code through entry points such as `instruction_pointer`, `instruction_pointer_set`, `kernel_stack_pointer`, `regs_return_value`, `regs_get_register`.
- Included from OpenRISC C or assembly sources that need exact constants, layouts, or helper signatures.

## Risks
Headers like this are easy to treat as inert, but small constant or inline-helper changes can silently desynchronize assembly, C, and userspace assumptions.

## Test/Build Signals
Build confidence mostly comes from inclusion by the architecture sources that consume these declarations and from successful compilation of those users.
