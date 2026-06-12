# Research: sources/linux/arch/alpha/include/asm/ptrace.h

## Purpose
Provides Alpha architecture declarations, inline helpers, or constants from `ptrace.h` for in-kernel consumers.

## Important APIs/Data Structures
- Key callable entry points: `regs_return_value`.
- Important macros/constants: `_ASMAXP_PTRACE_H, arch_has_single_step, user_mode, instruction_pointer, profile_pc, current_user_stack_pointer, task_pt_regs, current_pt_regs`.

## Control Flow
- Mostly header-driven control flow: callers enter through inline helpers such as `regs_return_value` and the logic expands at compile time.
- Macro definitions such as `_ASMAXP_PTRACE_H, arch_has_single_step, user_mode, instruction_pointer` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Includes `uapi/asm/ptrace.h`.

## Integration Points
- Integrated through Alpha kernel code that includes this header, plus generic subsystems expecting arch hooks or constants.

## Risks
- Much of the behavior is compile-time encoded in macros such as `_ASMAXP_PTRACE_H, arch_has_single_step, user_mode`, so misuse tends to fail indirectly in callers rather than locally.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
