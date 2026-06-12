# Research: sources/linux/drivers/irqchip/irq-riscv-aplic-direct.c

## Purpose
This file implements RISC-V APLIC direct mode, where APLIC interrupt delivery controllers forward wired interrupts directly to hart external interrupt inputs.

## Important APIs/data structures
- `struct aplic_direct` embeds common `aplic_priv`, the direct irq domain, and the CPU mask with configured IDCs.
- `struct aplic_idc` stores per-CPU hart index, IDC MMIO base, and owning direct controller.
- `aplic_direct_set_affinity()` programs APLIC target registers for a selected hart.
- `aplic_direct_handle_irq()` claims pending source IDs from per-CPU `CLAIMI` registers.

## Control flow
Setup allocates direct state, initializes common APLIC private state, parses each parent external interrupt to identify hart IDs, maps harts to CPUs, programs per-CPU IDC delivery, optionally rewrites default targets for the boot CPU hart index, and installs a chained handler on the RISC-V INTC external interrupt. It then enables global APLIC direct mode and creates a linear domain. The chained handler repeatedly claims pending source IDs and invokes mapped Linux IRQs.

## Dependencies
The driver depends on common APLIC helpers, RISC-V hart-to-CPU helpers, RISC-V INTC domain lookup, chained IRQ handling, CPU hotplug callbacks, OF or ACPI parent interrupt metadata, and APLIC MMIO definitions.

## Integration points
`aplic_direct_setup()` is called by the common APLIC platform probe when no MSI parent is present. It uses the global RISC-V INTC external IRQ as its parent and restores IDC delivery through `aplic_direct_restore_states()` during common APLIC resume.

## Risks
`aplic_direct_parent_irq` is global, so multiple direct APLIC instances share one parent chained handler assumption. Setup succeeds only if at least one IDC maps to an online CPU. Affinity depends on valid hart index metadata; wrong firmware can route all sources to an unintended CPU.

## Test/build signals
Runtime signals include the info log showing interrupt and CPU counts, a chained handler installed for `RV_IRQ_EXT`, CPU hotplug enabling/disabling the parent percpu IRQ, successful source claiming from `CLAIMI`, and working affinity changes across configured CPUs.
