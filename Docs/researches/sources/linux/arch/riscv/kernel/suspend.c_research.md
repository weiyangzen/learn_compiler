# Research: sources/linux/arch/riscv/kernel/suspend.c

## Purpose
This file provides RISC-V kernel support code in `sources/linux/arch/riscv/kernel/suspend.c`. No need to save/restore IP CSR (i.e. MIP or SIP) because: 1. For no-MMU (M-mode) kernel, the bits in MIP are set by external devices (such as interrupt controller, timer, etc). 2. For MMU (S-mode) kernel, the bits in SIP are set by

## Important APIs/Data Structures
Top-level routines include `suspend_save_csrs`, `suspend_restore_csrs`, `cpu_suspend`, `sbi_system_suspend`, `sbi_system_suspend_enter`, `sbi_system_suspend_init`, `sbi_suspend_finisher`, `riscv_sbi_hart_suspend`. Important type declarations include `struct suspend_context context = { 0 };`; `struct sbiret ret;`; `struct sbiret ret;`.

## Control Flow
Top-level flow is organized around `suspend_save_csrs`, `suspend_restore_csrs`, `cpu_suspend`, with the remaining helpers covering subordinate paths and validation steps.

## Dependencies
Primary headers: `<linux/ftrace.h>`, `<linux/suspend.h>`, `<asm/csr.h>`, `<asm/sbi.h>`, `<asm/suspend.h>`.

## Integration Points
Registration or externally visible hooks include `arch_initcall(sbi_system_suspend_init);`. Within the allowed subset, `suspend_restore_csrs` is referenced by `suspend_entry.S`.

## Risks
The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery. Firmware interface assumptions are fragile; wrong SBI versioning or hart mappings can produce silent partial failures across CPUs.

## Test/Build Signals
Runtime exposure is visible through hooks such as `arch_initcall(sbi_system_suspend_init);`.
