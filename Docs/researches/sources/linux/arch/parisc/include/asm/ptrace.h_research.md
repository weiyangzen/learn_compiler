# Research: sources/linux/arch/parisc/include/asm/ptrace.h

## Purpose
Architecture header that defines PARISC ptrace register helpers and task register accessors.

## Important APIs/Data Structures
Defined inline/local routines: `regs_return_value`. Important macros/constants: `task_regs`, `arch_has_single_step`, `arch_has_block_step`, `user_mode`, `user_space`, `instruction_pointer`, `user_stack_pointer`, `MAX_REG_OFFSET`, `kernel_stack_pointer`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers.

## Dependencies
Direct include dependencies: `asm/assembly.h`, `uapi/asm/ptrace.h`.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Inline assembly and memory-order assumptions must stay consistent with the hardware model and compiler behavior.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here. Because the file touches ABI-facing headers, syscall or userspace compatibility tests are especially relevant.
