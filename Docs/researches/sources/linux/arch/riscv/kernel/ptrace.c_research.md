# Research: sources/linux/arch/riscv/kernel/ptrace.c

## Purpose
This file provides RISC-V kernel support code in `sources/linux/arch/riscv/kernel/ptrace.c`. Copied from arch/tile/kernel/ptrace.c

## Important APIs/Data Structures
Top-level routines include `riscv_gpr_get`, `riscv_gpr_set`, `riscv_fpr_get`, `riscv_fpr_set`, `riscv_vr_get`, `invalid_ptrace_v_csr`, `riscv_vr_set`, `riscv_vr_active`. Important type declarations include `enum riscv_regset {`; `struct membuf to)`; `struct pt_regs *regs;`; `struct membuf to)`; `struct __riscv_d_ext_state *fstate = &target->thread.fstate;`; `struct __riscv_d_ext_state *fstate = &target->thread.fstate;`.

## Control Flow
Top-level flow is organized around `riscv_gpr_get`, `riscv_gpr_set`, `riscv_fpr_get`, with the remaining helpers covering subordinate paths and validation steps. Switch-based dispatch selects behavior from enumerated causes, instruction classes, feature keys, or restart cases. User-context paths validate and stage data before writing back into live task or register state.

## Dependencies
Primary headers: `<asm/vector.h>`, `<asm/ptrace.h>`, `<asm/syscall.h>`, `<asm/thread_info.h>`, `<asm/switch_to.h>`, `<linux/audit.h>`, `<linux/compat.h>`, `<linux/ptrace.h>`, `<linux/elf.h>`, `<linux/regset.h>`, ....

## Integration Points
Registration or externally visible hooks include `* regs_query_register_offset() - query register offset from its name`; `* regs_query_register_offset() returns the offset of a register in struct`; `int regs_query_register_offset(const char *name)`.

## Risks
User memory marshaling is a key risk area; layout drift or partial-copy handling bugs can corrupt architectural state or return the wrong fault mode. The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery.

## Test/Build Signals
No dedicated harness is defined in this file alone; the main signal is whether the object is reachable from the arch build and whether any init or exported entry point compiles cleanly.
