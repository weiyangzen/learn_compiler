# Research: sources/linux/arch/openrisc/kernel/setup.c

## Purpose
OpenRISC architecture setup code covering early CPU discovery, memory sizing, boot command line handling, delay calibration, and `/proc/cpuinfo` exposition.

## Important APIs/Data Structures
- functions: `setup_memory`, `print_cpuinfo`, `setup_cpuinfo`, `or1k_early_setup`, `extract_value_bits`, `extract_value`, `calibrate_delay`, `setup_arch`
- data structures/types: `struct cpuinfo_or1k`, `struct device_node`, `struct seq_file`, `struct seq_operations`

## Control Flow
The runtime behavior is centered on the functions and labels defined here; the file wires architecture-specific state into generic kernel subsystems using the declarations visible in this translation unit.

## Dependencies
- Direct includes: `linux/errno.h`, `linux/sched.h`, `linux/kernel.h`, `linux/mm.h`, `linux/stddef.h`, `linux/unistd.h`, `linux/ptrace.h`, `linux/slab.h`

## Integration Points
- Consumed by neighboring architecture code through entry points such as `setup_memory`, `print_cpuinfo`, `setup_cpuinfo`, `or1k_early_setup`, `extract_value_bits`.
- Hooks into generic kernel subsystems such as scheduling, tracing, MM, clockevents, device tree, or module loading depending on the specific entry points in this file.

## Risks
The main risks are architecture-specific drift and weak test coverage: low-level code here often compiles cleanly even when register assumptions, memory ordering, or ABI details are wrong.

## Test/Build Signals
Useful signals are clean compilation with the surrounding architecture config enabled and runtime exercise of the subsystem paths this file implements.
