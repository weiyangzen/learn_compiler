# Research: sources/linux/arch/riscv/kernel/reset.c

## Purpose
This file provides RISC-V kernel support code in `sources/linux/arch/riscv/kernel/reset.c`, centered on `default_power_off` and the related helpers in the same translation unit.

## Important APIs/Data Structures
Top-level routines include `default_power_off`, `machine_restart`, `machine_halt`, `machine_power_off`. Exported symbols include `pm_power_off`.

## Control Flow
Top-level flow is organized around `default_power_off`, `machine_restart`, `machine_halt`, with the remaining helpers covering subordinate paths and validation steps.

## Dependencies
Primary headers: `<linux/reboot.h>`, `<linux/pm.h>`.

## Integration Points
Exports symbols for wider kernel use: `pm_power_off`.

## Risks
The main risk is architectural drift against neighboring headers, feature bits, and calling conventions in the RISC-V arch subtree.

## Test/Build Signals
No dedicated harness is defined in this file alone; the main signal is whether the object is reachable from the arch build and whether any init or exported entry point compiles cleanly.
