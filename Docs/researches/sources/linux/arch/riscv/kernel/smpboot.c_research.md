# Research: sources/linux/arch/riscv/kernel/smpboot.c

## Purpose
This file provides RISC-V kernel support code in `sources/linux/arch/riscv/kernel/smpboot.c`. SMP initialisation and IPI support Based on arch/arm64/kernel/smp.c

## Important APIs/Data Structures
Top-level routines include `smp_prepare_cpus`, `for_each_possible_cpu`, `acpi_parse_rintc`, `acpi_parse_and_init_cpus`, `of_parse_and_init_cpus`, `for_each_of_cpu_node`, `setup_smp`, `start_secondary_cpu`. Important type declarations include `struct acpi_madt_rintc *processor = (struct acpi_madt_rintc *)header;`; `struct device_node *dn;`; `struct mm_struct *mm = &init_mm;`.

## Control Flow
Top-level flow is organized around `smp_prepare_cpus`, `for_each_possible_cpu`, `acpi_parse_rintc`, with the remaining helpers covering subordinate paths and validation steps. Per-CPU or table iteration is used to aggregate state before exposing a single architecture-visible result.

## Dependencies
Primary headers: `<linux/acpi.h>`, `<linux/arch_topology.h>`, `<linux/module.h>`, `<linux/init.h>`, `<linux/kernel.h>`, `<linux/mm.h>`, `<linux/sched.h>`, `<linux/kernel_stat.h>`, `<linux/notifier.h>`, `<linux/cpu.h>`, ....

## Integration Points
Integration is local to the RISC-V arch subtree through direct calls, shared structs, and feature-dependent object selection.

## Risks
The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery. Firmware interface assumptions are fragile; wrong SBI versioning or hart mappings can produce silent partial failures across CPUs.

## Test/Build Signals
No dedicated harness is defined in this file alone; the main signal is whether the object is reachable from the arch build and whether any init or exported entry point compiles cleanly.
