# Research: sources/linux/arch/riscv/kernel/sbi_ecall.c

## Purpose
This file provides RISC-V kernel support code in `sources/linux/arch/riscv/kernel/sbi_ecall.c`. #include <asm/sbi.h> #define CREATE_TRACE_POINTS #include <asm/trace.h> long __sbi_base_ecall(int fid) { struct sbiret ret; ret = sbi_ecall(SBI_EXT_BASE, fid, 0, 0, 0, 0, 0, 0); if (!ret.error)

## Important APIs/Data Structures
Top-level routines include `__sbi_base_ecall`. Important type declarations include `struct sbiret ret;`; `struct sbiret __sbi_ecall(unsigned long arg0, unsigned long arg1,`; `struct sbiret ret;`. Exported symbols include `__sbi_base_ecall`, `__sbi_ecall`.

## Control Flow
Top-level flow is organized around `__sbi_base_ecall`, with the remaining helpers covering subordinate paths and validation steps.

## Dependencies
Primary headers: `<asm/sbi.h>`, `<asm/trace.h>`.

## Integration Points
Exports symbols for wider kernel use: `__sbi_base_ecall`, `__sbi_ecall`. Within the allowed subset, `__sbi_base_ecall` is referenced by `sbi.c`.

## Risks
The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery. Firmware interface assumptions are fragile; wrong SBI versioning or hart mappings can produce silent partial failures across CPUs.

## Test/Build Signals
No dedicated harness is defined in this file alone; the main signal is whether the object is reachable from the arch build and whether any init or exported entry point compiles cleanly.
