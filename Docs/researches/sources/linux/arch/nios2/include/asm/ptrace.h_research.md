# Research: sources/linux/arch/nios2/include/asm/ptrace.h

## Purpose
This header provides register-frame layout and ptrace-visible access definitions for the Nios II port, typically as inline helpers, ABI definitions, or compile-time constants.

## Important APIs/Data Structures
- Key types or state carriers include `pt_regs`, `switch_stack`.
- Important macros and constants include `_ASM_NIOS2_PTRACE_H`, `user_mode`, `instruction_pointer`, `profile_pc`, `user_stack_pointer`, `current_pt_regs`.
- The file is built around dependencies from `<uapi/asm/ptrace.h>`.

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.
- Control flow includes switch-based decoding of architecture causes, flags, or operation selectors.

## Dependencies
- Direct include dependencies are `<uapi/asm/ptrace.h>`.
- Cross-file linkage is visible through declarations such as `show_regs`.

## Integration Points
- It feeds the trap, syscall, and process-management paths in `sources/linux/arch/nios2/kernel/`, including `entry.S`, `ptrace.c`, `signal.c`, and `traps.c`.

## Risks
- This code sits on exception, syscall, or context-switch paths, so ABI drift or saved-register mistakes can break every user/kernel transition on the architecture.
- Because this code is architecture-local, many regressions show up only when booting or running the target port rather than in generic host-side tests.

## Test/Build Signals
- Compile-time consumers should resolve macros such as `_ASM_NIOS2_PTRACE_H`, `user_mode`, `instruction_pointer`, `profile_pc`, `user_stack_pointer`, `current_pt_regs` without needing fallback generic definitions.
- Userspace-facing validation comes from successful header export and ABI consumers such as debuggers, signal delivery, or syscall entry remaining aligned.
