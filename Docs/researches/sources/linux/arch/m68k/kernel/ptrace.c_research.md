# Research: sources/linux/arch/m68k/kernel/ptrace.c

## Purpose
This file implements m68k ptrace register access, single-step control, syscall-tracing hooks, and minimal regset support for FDPIC ELF core dumping.

## Important APIs/data structures
Important helpers include `get_reg()`, `put_reg()`, `singlestep_disable()`, `ptrace_disable()`, `user_enable_single_step()`, `user_enable_block_step()`, `user_disable_single_step()`, `arch_ptrace()`, `syscall_trace_enter()`, `syscall_trace_leave()`, and `task_user_regset_view()`. The `regoff[]` table maps ptrace register numbers to offsets within `struct pt_regs` and `struct switch_stack`.

## Control flow
`arch_ptrace()` switches on ptrace requests and either reads/writes individual registers, bulk-register sets, floating-point state, or thread-local storage. Status-register writes are masked through `SR_MASK`, and trace bits are managed with `TRACE_BITS`, `T0_BIT`, and `T1_BIT`. Syscall trace hooks report entry/exit around seccomp checks. Optional regset code exposes GPR/FPU notes for FDPIC coredumps.

## Dependencies
It depends on scheduler/task-stack internals, generic ptrace/regset APIs, seccomp, ELF notes, and m68k thread/register layouts.

## Integration points
The file shares `pt_regs` and `switch_stack` layout assumptions with `process.c`, signal handling, and low-level syscall entry. `ptrace.h` exports the syscall trace hooks used elsewhere.

## Risks
Offset math is architecture-specific and fragile. Incorrect `stkadj` handling for `PT_SR`/`PT_PC` would read or write the wrong frame. FPU emulation format conversions are another subtle compatibility risk.

## Test/build signals
Runtime signals are working `gdb` register access, single-step/block-step behavior, seccomp interaction, and correct core notes for FDPIC. Build-time coverage is feature-sensitive, especially `CONFIG_MMU`, `CONFIG_FPU`, and `CONFIG_BINFMT_ELF_FDPIC`.
