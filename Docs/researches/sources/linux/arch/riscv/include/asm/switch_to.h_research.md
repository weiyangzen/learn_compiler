# Research: sources/linux/arch/riscv/include/asm/switch_to.h

## Purpose
Provides RISC-V execution, task-state, or trap/syscall support definitions for `switch_to.h`.

## Important APIs/Data Structures
- Callable helpers and entry points include `__fstate_save`, `__fstate_restore`, `__fstate_clean`, `fstate_off`, `fstate_save`, `fstate_restore`.
- Key types or ABI containers include `struct task_struct`, `struct pt_regs`.
- Notable constants or macros include `_ASM_RISCV_SWITCH_TO_H`, `fstate_save`, `fstate_restore`, `__switch_to_fpu`, `__set_prev_cpu`, `switch_to`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `__fstate_save`, `__fstate_restore`, `__fstate_clean`, `fstate_off`, `fstate_save`, `fstate_restore` to fold RISC-V policy directly into the call site. Config guards such as `CONFIG_FPU`, `CONFIG_SMP` select variants.

## Dependencies
- Explicit includes: `linux/jump_label.h`, `linux/sched/task_stack.h`, `linux/mm_types.h`, `asm/vector.h`, `asm/cpufeature.h`, `asm/processor.h`, `asm/ptrace.h`, `asm/csr.h`.
- Compile-time behavior is gated by `CONFIG_FPU`, `CONFIG_SMP`.

## Integration Points
Integrated with trap entry/exit, syscall dispatch, ptrace, task switching, or probe infrastructure depending on the specific header. These definitions are typically pulled into hot paths rather than wrapped behind a separate library boundary.

## Risks
This file influences hot execution paths such as task state, syscalls, signal handling, probing, or context switching. Small ABI or ordering mistakes can produce crashes that are hard to localize.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_FPU`, `CONFIG_SMP` is enabled and the corresponding RISC-V code paths are compiled or exercised.
