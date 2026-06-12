# Research: sources/linux/arch/mips/kernel/reset.c

## Purpose
This file provides generic MIPS machine restart, halt, and power-off behavior, with machine-specific override hooks and a common fallback path that parks CPUs in a safe hang loop.

## Important APIs/data structures
- Function pointers `_machine_restart`, `_machine_halt`, and `pm_power_off`.
- Public entry points `machine_restart`, `machine_halt`, `machine_power_off`.
- Internal fallback helper `machine_hang()`.

## Control flow
Each top-level power-state API first invokes any machine-specific callback if present. Restart and power-off also call the generic kernel restart/power-off helpers. On SMP builds they disable preemption and stop secondary CPUs, then fall back to `machine_hang()` if control returns unexpectedly. `machine_hang()` disables interrupts, masks CP0 interrupt enables, repeatedly issues `wait` or `cpu_wait()` if available, and clears the timer compare register so pending timer interrupts do not continually wake the CPU.

## Dependencies
The file depends on generic reboot/PM infrastructure, local interrupt control, CPU feature flags such as `cpu_has_mips_r` and `cpu_has_counter`, and optional board code that installs machine-specific callbacks.

## Integration points
Board and platform code integrate by assigning `_machine_restart`, `_machine_halt`, or `pm_power_off`. Generic kernel reboot and power management logic calls the exported machine hooks defined here.

## Risks
This is last-resort control-flow code. Interrupt masking and `wait` behavior vary across CPUs, so the fallback loop is deliberately conservative. Incorrect callback registration or SMP stop sequencing would show up as hung or partially alive systems during reboot/shutdown.

## Test/build signals
The main runtime signals are reliable reboot, halt, and power-off behavior on target boards, plus graceful fallback to a quiet hang if a firmware callback fails. Build success is simple, but functional validation requires real hardware or platform emulation.
