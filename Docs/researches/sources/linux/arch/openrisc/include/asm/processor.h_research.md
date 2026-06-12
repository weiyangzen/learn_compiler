# Research: sources/linux/arch/openrisc/include/asm/processor.h

## Purpose
Architecture-private process and thread-state definitions for OpenRISC, including status-register defaults, task register access helpers, and the `thread_struct` contract shared with low-level entry and scheduler code.

## Important APIs/Data Structures
- declarations: `start_thread`, `__get_wchan`, `show_registers`
- data structures/types: `struct task_struct`, `struct thread_struct`, `struct is`, `struct pt_regs`
- macros/constants: `__ASM_OPENRISC_PROCESSOR_H`, `STACK_TOP`, `STACK_TOP_MAX`, `KERNEL_SR`, `USER_SR`, `TASK_SIZE`, `TASK_UNMAPPED_BASE`, `user_regs`, `task_pt_regs`, `INIT_SP`

## Control Flow
The file has no runtime control flow of its own; its effect comes from the constants, type layouts, or declarations that downstream code consumes.

## Dependencies
- Direct includes: `asm/spr_defs.h`, `asm/page.h`, `asm/ptrace.h`

## Integration Points
- Exposes declarations such as `start_thread`, `__get_wchan`, `show_registers` to other OpenRISC translation units.
- Included from OpenRISC C or assembly sources that need exact constants, layouts, or helper signatures.

## Risks
Headers like this are easy to treat as inert, but small constant or inline-helper changes can silently desynchronize assembly, C, and userspace assumptions.

## Test/Build Signals
Build confidence mostly comes from inclusion by the architecture sources that consume these declarations and from successful compilation of those users.
