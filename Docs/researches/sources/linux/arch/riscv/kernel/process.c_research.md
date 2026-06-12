# Research: sources/linux/arch/riscv/kernel/process.c

## Purpose
This file provides RISC-V kernel support code in `sources/linux/arch/riscv/kernel/process.c`. Chen Liqin <liqin.chen@sunplusct.com> Lennox Wu <lennox.wu@sunplusct.com>

## Important APIs/Data Structures
Top-level routines include `arch_cpu_idle`, `set_unalign_ctl`, `get_unalign_ctl`, `__show_regs`, `show_regs`, `arch_align_stack`, `compat_elf_check_arch`, `compat_mode_detect`. Important type declarations include `struct pt_regs *childregs = task_pt_regs(p);`; `struct thread_info *ti = task_thread_info(task);`; `struct mm_struct *mm = task->mm;`; `struct thread_info *ti = task_thread_info(task);`. Exported symbols include `__stack_chk_guard`.

## Control Flow
Top-level flow is organized around `arch_cpu_idle`, `set_unalign_ctl`, `get_unalign_ctl`, with the remaining helpers covering subordinate paths and validation steps. Switch-based dispatch selects behavior from enumerated causes, instruction classes, feature keys, or restart cases. Trap and exception wrappers preserve entry/exit invariants around the main body.

## Dependencies
Primary headers: `<linux/bitfield.h>`, `<linux/cpu.h>`, `<linux/kernel.h>`, `<linux/sched.h>`, `<linux/sched/debug.h>`, `<linux/sched/task_stack.h>`, `<linux/tick.h>`, `<linux/ptrace.h>`, `<linux/uaccess.h>`, `<linux/personality.h>`, ....

## Integration Points
Exports symbols for wider kernel use: `__stack_chk_guard`. Registration or externally visible hooks include `early_initcall(compat_mode_detect);`; `if (!register_sysctl("abi", tagged_addr_sysctl_table))`; `core_initcall(tagged_addr_init);`. Within the allowed subset, `__show_regs` is referenced by `traps.c`; `show_regs` is referenced by `traps.c`.

## Risks
The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery. Firmware interface assumptions are fragile; wrong SBI versioning or hart mappings can produce silent partial failures across CPUs.

## Test/Build Signals
Runtime exposure is visible through hooks such as `early_initcall(compat_mode_detect);`; `core_initcall(tagged_addr_init);`.
