# Research: sources/linux/arch/riscv/kernel/riscv_ksyms.c

## Purpose
This file provides RISC-V kernel support code in `sources/linux/arch/riscv/kernel/riscv_ksyms.c`. Assembly functions that may be used (directly or indirectly) by modules

## Important APIs/Data Structures
Exported symbols include `memset`, `memcpy`, `memmove`, `__memset`, `__memcpy`, `__memmove`.

## Control Flow
Most of the logic is expressed through definitions, declarations, or registration metadata rather than a long sequence of top-level functions.

## Dependencies
Primary headers: `<linux/export.h>`, `<linux/uaccess.h>`.

## Integration Points
Exports symbols for wider kernel use: `memset`, `memcpy`, `memmove`, `__memset`, `__memcpy`, `__memmove`.

## Risks
The main risk is architectural drift against neighboring headers, feature bits, and calling conventions in the RISC-V arch subtree.

## Test/Build Signals
No dedicated harness is defined in this file alone; the main signal is whether the object is reachable from the arch build and whether any init or exported entry point compiles cleanly.
