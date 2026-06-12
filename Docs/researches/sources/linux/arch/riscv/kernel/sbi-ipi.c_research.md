# Research: sources/linux/arch/riscv/kernel/sbi-ipi.c

## Purpose
This file provides RISC-V kernel support code in `sources/linux/arch/riscv/kernel/sbi-ipi.c`. Multiplex several IPIs over a single HW IPI.

## Important APIs/Data Structures
Top-level routines include `sbi_ipi_handle`, `sbi_ipi_starting_cpu`, `sbi_ipi_init`. Important type declarations include `struct irq_chip *chip = irq_desc_get_chip(desc);`; `struct irq_domain *domain;`. Exported symbols include `riscv_sbi_for_rfence`.

## Control Flow
Top-level flow is organized around `sbi_ipi_handle`, `sbi_ipi_starting_cpu`, `sbi_ipi_init`, with the remaining helpers covering subordinate paths and validation steps. Switch-based dispatch selects behavior from enumerated causes, instruction classes, feature keys, or restart cases.

## Dependencies
Primary headers: `<linux/cpu.h>`, `<linux/init.h>`, `<linux/irq.h>`, `<linux/irqchip/chained_irq.h>`, `<linux/irqdomain.h>`, `<asm/sbi.h>`.

## Integration Points
Exports symbols for wider kernel use: `riscv_sbi_for_rfence`. Registration or externally visible hooks include `cpuhp_setup_state(CPUHP_AP_IRQ_RISCV_SBI_IPI_STARTING,`.

## Risks
The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery. Firmware interface assumptions are fragile; wrong SBI versioning or hart mappings can produce silent partial failures across CPUs.

## Test/Build Signals
No dedicated harness is defined in this file alone; the main signal is whether the object is reachable from the arch build and whether any init or exported entry point compiles cleanly.
