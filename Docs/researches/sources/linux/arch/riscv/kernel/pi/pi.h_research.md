# Research: sources/linux/arch/riscv/kernel/pi/pi.h

## Purpose
This file provides RISC-V kernel support code in `sources/linux/arch/riscv/kernel/pi/pi.h`. #ifndef _RISCV_PI_H_ #define _RISCV_PI_H_ #include <linux/types.h> The following functions are exported (but prefixed). Declare them here so that LLVM does not complain it lacks the 'static' keyword (which, if

## Important APIs/Data Structures
Key macros include `#define _RISCV_PI_H_`.

## Control Flow
Most of the logic is expressed through definitions, declarations, or registration metadata rather than a long sequence of top-level functions.

## Dependencies
Primary headers: `<linux/types.h>`.

## Integration Points
Integration is local to the RISC-V arch subtree through direct calls, shared structs, and feature-dependent object selection.

## Risks
The main risk is architectural drift against neighboring headers, feature bits, and calling conventions in the RISC-V arch subtree.

## Test/Build Signals
No dedicated harness is defined in this file alone; the main signal is whether the object is reachable from the arch build and whether any init or exported entry point compiles cleanly.
