# Research: sources/linux/arch/riscv/kernel/syscall_table.c

## Purpose
This file provides RISC-V kernel support code in `sources/linux/arch/riscv/kernel/syscall_table.c`.

## Important APIs/Data Structures
The file exposes a small interface whose important surface area is mostly its symbol names, labels, and inclusion in the surrounding arch build rules.

## Control Flow
Most of the logic is expressed through definitions, declarations, or registration metadata rather than a long sequence of top-level functions.

## Dependencies
Primary headers: `<linux/linkage.h>`, `<linux/syscalls.h>`, `<asm-generic/syscalls.h>`, `<asm/syscall.h>`, `<asm/syscall_table.h>`, `<asm/syscall_table.h>`.

## Integration Points
Integration is local to the RISC-V arch subtree through direct calls, shared structs, and feature-dependent object selection.

## Risks
The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery.

## Test/Build Signals
No dedicated harness is defined in this file alone; the main signal is whether the object is reachable from the arch build and whether any init or exported entry point compiles cleanly.
