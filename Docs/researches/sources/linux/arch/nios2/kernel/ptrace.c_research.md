# Research: sources/linux/arch/nios2/kernel/ptrace.c

## Purpose
This translation unit implements register-frame layout and ptrace-visible access definitions for the Nios II port and binds architecture-specific conventions to generic kernel subsystems.

## Important APIs/Data Structures
- Primary callable routines include `genregs_get`, `genregs_set`, `ptrace_disable`, `arch_ptrace`, `do_syscall_trace_enter`, `do_syscall_trace_exit`.
- Key types or state carriers include `nios2_regset`.
- Static tables or dispatch arrays such as `nios2_regsets` shape lookup or exception-routing behavior.
- Important macros and constants include `REG_IGNORE_RANGE`, `REG_IN_ONE`, `REG_IN_RANGE`.
- The file is built around dependencies from `<linux/elf.h>`, `<linux/errno.h>`, `<linux/kernel.h>`, `<linux/mm.h>`, `<linux/ptrace.h>`, `<linux/regset.h>`.

## Control Flow
- The source is organized around `genregs_get`, `genregs_set`, `ptrace_disable`, `arch_ptrace`, `do_syscall_trace_enter`, `do_syscall_trace_exit`, which appear in the order callers or boot paths consume them.
- Control flow includes switch-based decoding of architecture causes, flags, or operation selectors.

## Dependencies
- Direct include dependencies are `<linux/elf.h>`, `<linux/errno.h>`, `<linux/kernel.h>`, `<linux/mm.h>`, `<linux/ptrace.h>`, `<linux/regset.h>`, `<linux/sched.h>`, `<linux/sched/task_stack.h>`.

## Integration Points
- This file sits on the main Nios II control path and depends on the architecture headers under `sources/linux/arch/nios2/include/asm/` and `sources/linux/arch/nios2/include/uapi/asm/`.
- Its externally visible behavior is coupled to the MM, trap, and ABI support code elsewhere in `sources/linux/arch/nios2/mm/` and `sources/linux/arch/nios2/kernel/`.

## Risks
- This code sits on exception, syscall, or context-switch paths, so ABI drift or saved-register mistakes can break every user/kernel transition on the architecture.
- Because this code is architecture-local, many regressions show up only when booting or running the target port rather than in generic host-side tests.

## Test/Build Signals
- Link-time visibility of routines like `genregs_get`, `genregs_set`, `ptrace_disable`, `arch_ptrace`, `do_syscall_trace_enter`, `do_syscall_trace_exit` is a direct build signal for this file.
- Userspace-facing validation comes from successful header export and ABI consumers such as debuggers, signal delivery, or syscall entry remaining aligned.
