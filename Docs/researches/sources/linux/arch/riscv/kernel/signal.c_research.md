# Research: sources/linux/arch/riscv/kernel/signal.c

## Purpose
This file provides RISC-V kernel support code in `sources/linux/arch/riscv/kernel/signal.c`. Chen Liqin <liqin.chen@sunplusct.com> Lennox Wu <lennox.wu@sunplusct.com>

## Important APIs/Data Structures
Top-level routines include `restore_fp_state`, `save_fp_state`, `save_v_state`, `__restore_v_state`, `save_cfiss_state`, `__restore_cfiss_state`, `restore_sigcontext`, `get_rt_frame_size`. Important type declarations include `struct rt_sigframe {`; `struct siginfo info;`; `struct ucontext uc;`; `union __riscv_fp_state __user *sc_fpregs)`; `struct __riscv_d_ext_state __user *state = &sc_fpregs->d;`; `union __riscv_fp_state __user *sc_fpregs)`.

## Control Flow
Top-level flow is organized around `restore_fp_state`, `save_fp_state`, `save_v_state`, with the remaining helpers covering subordinate paths and validation steps. Switch-based dispatch selects behavior from enumerated causes, instruction classes, feature keys, or restart cases. User-context paths validate and stage data before writing back into live task or register state. Trap and exception wrappers preserve entry/exit invariants around the main body.

## Dependencies
Primary headers: `<linux/compat.h>`, `<linux/signal.h>`, `<linux/uaccess.h>`, `<linux/syscalls.h>`, `<linux/resume_user_mode.h>`, `<linux/linkage.h>`, `<linux/entry-common.h>`, `<asm/ucontext.h>`, `<asm/vdso.h>`, `<asm/signal.h>`, ....

## Integration Points
Registration or externally visible hooks include `SYSCALL_DEFINE0(rt_sigreturn)`.

## Risks
User memory marshaling is a key risk area; layout drift or partial-copy handling bugs can corrupt architectural state or return the wrong fault mode. The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery.

## Test/Build Signals
Runtime exposure is visible through hooks such as `SYSCALL_DEFINE0(rt_sigreturn)`.
