# Research: sources/linux/arch/hexagon/kernel/reset.c

## Purpose
This file provides the machine poweroff, halt, and restart hooks for Hexagon. It is the architecture adapter that converts generic reboot requests into VM stop behavior.

## Important APIs/Data Structures
The exported hooks are `machine_power_off()`, `machine_halt()`, and `machine_restart(char *cmd)`, plus the exported variable symbol `pm_power_off`. The implementation uses the VM stop primitive from `<asm/hexagon_vm.h>` rather than board-local reset logic.

## Control Flow
Each generic machine-control entry point funnels into a stop operation suitable for the Hexagon virtualized environment. There is no elaborate sequencing in this file; it exists to satisfy the architecture reboot interface with minimal behavior.

## Dependencies
It depends on generic reboot declarations, SMP helpers, and the Hexagon VM control interface. The semantics assume that stopping the VM is the correct architecture-level response for halt, restart, and poweroff requests.

## Integration Points
The generic kernel reboot path calls these hooks, and exported `pm_power_off` lets other subsystems or modules trigger the same shutdown path. SMP stop behavior interacts with `smp.c` because system shutdown must quiesce all CPUs consistently.

## Risks
Conflating restart, halt, and poweroff onto a VM stop path may be functionally correct in this environment but can hide distinctions expected by firmware or management layers. Minimal shutdown logic also means there is little room for graceful recovery if the VM control call fails.

## Test/Build Signals
This file is always built as part of the Hexagon kernel. Runtime validation comes from successful reboot, halt, and poweroff behavior without leaving CPUs spinning or the VM in an inconsistent state.
