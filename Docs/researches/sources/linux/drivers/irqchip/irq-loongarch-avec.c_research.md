# Research: sources/linux/drivers/irqchip/irq-loongarch-avec.c

## Purpose
This file implements the LoongArch AVEC interrupt controller, providing vector allocation, MSI message composition, interrupt dispatch from CPU vector state, CPU hotplug handling, and ACPI MSI cascade initialization.

## Important APIs/Data Structures
`struct avecintc_chip` stores the global lock, fwnode, irqdomain, vector matrix, and MSI base address. `struct avecintc_data` stores current and previous CPU/vector assignment plus migration state. Per-CPU `irq_map` maps vectors to descriptors; SMP builds also maintain per-CPU pending migration lists.

## Control Flow
Initialization creates a named fwnode, tree irqdomain, maps the AVEC parent CPU interrupt, initializes the vector matrix, installs the chained dispatcher, registers CPU hotplug callbacks, and enables AVEC hardware. Domain allocation creates per-IRQ vector state, allocates a vector from the matrix on an online CPU, stores the descriptor in the per-CPU map, and installs an edge irqchip. Dispatch repeatedly reads `LOONGARCH_CSR_IRR`, decodes valid vectors, and handles mapped descriptors. Affinity changes allocate a new vector, update the new CPU map, and queue cleanup of the old vector through an IPI-driven completion path.

## Dependencies
The driver depends on LoongArch CSR/IOCSR helpers, irq matrix allocation, per-CPU data, SMP IPI hooks, cpuhotplug, MSI helpers, ACPI MADT MSI PIC parsing, and Loongson shared definitions in `irq-loongson.h`.

## Integration Points
`avecintc_acpi_init()` is called from the LoongArch CPU interrupt controller when AVEC hardware is available. `pch_msi_acpi_init_avec()` receives the AVEC domain so platform MSI interrupts can allocate AVEC vectors. `irq_compose_msi_msg` encodes target CPU and vector into MSI address bits.

## Risks
Vector migration is asynchronous and can return `-EBUSY` while a previous move is pending. Correct cleanup depends on `complete_irq_moving()` observing the old vector no longer pending. The per-CPU map must stay synchronized with the vector matrix under the global lock. Unexpected unmapped vectors are reported as spurious interrupts.

## Test/Build Signals
Build requires LoongArch, SMP/cpuhotplug for migration paths, MSI support, and irq matrix APIs. Runtime signals include successful AVEC domain creation, vector allocation under load, working MSI delivery, CPU hotplug online/offline callbacks, and no unexpected vector warnings.
