# Research: sources/linux/arch/hexagon/kernel/ptrace.c

## Purpose
This file implements Hexagon ptrace and user-regset support. It exposes the saved register state to debuggers, controls architecture single-step state, and routes ptrace requests into the generic regset framework.

## Important APIs/Data Structures
Key routines are `user_enable_single_step()`, `user_disable_single_step()`, `genregs_get()`, `genregs_set()`, `task_user_regset_view()`, `ptrace_disable()`, and `arch_ptrace()`. The `INEXT` macro and `enum hexagon_regset` help define the mapping between `struct pt_regs` storage and `struct user_regs_struct` offsets.

## Control Flow
The get/set regset callbacks translate between the kernel save area and the user ABI register block, while single-step helpers toggle the relevant trap bit in the child’s saved state. `arch_ptrace()` dispatches architecture-specific ptrace operations after generic validation.

## Dependencies
The file depends on generic ptrace, regset, ELF, and task-stack headers plus `<asm/user.h>` for the user-visible register layout. It also depends on `registers.h` helper macros and the exact in-memory `pt_regs` ordering.

## Integration Points
It sits between the scheduler’s saved task state and user-space debuggers, and it shares ABI assumptions with `include/uapi/asm/user.h`, `include/uapi/asm/registers.h`, `kernel/kgdb.c`, and `kernel/signal.c`. Regset views produced here are what core-dump and ptrace infrastructure consume for Hexagon.

## Risks
Any mismatch between kernel-register and user-register mappings corrupts debugging output and can write wrong values back into a stopped task. Single-step handling is also risky because it crosses ptrace policy and trap-delivery behavior.

## Test/Build Signals
Compile coverage is direct through `ptrace.o`. Runtime signals include successful `PTRACE_GETREGSET` and `PTRACE_SETREGSET`, correct single-step behavior, and consistency between ptrace, signal frames, and KGDB register views.
