# Research: sources/linux/arch/riscv/kernel/soc.c

## Purpose
This file provides RISC-V kernel support code in `sources/linux/arch/riscv/kernel/soc.c`. This is called extremely early, before parse_dtb(), to allow initializing SoC hardware before memory or any device driver initialization.

## Important APIs/Data Structures
Top-level routines include `soc_early_init`.

## Control Flow
Top-level flow is organized around `soc_early_init`, with the remaining helpers covering subordinate paths and validation steps.

## Dependencies
Primary headers: `<linux/init.h>`, `<linux/libfdt.h>`, `<linux/pgtable.h>`, `<asm/soc.h>`.

## Integration Points
Integration is local to the RISC-V arch subtree through direct calls, shared structs, and feature-dependent object selection.

## Risks
The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery.

## Test/Build Signals
No dedicated harness is defined in this file alone; the main signal is whether the object is reachable from the arch build and whether any init or exported entry point compiles cleanly.
