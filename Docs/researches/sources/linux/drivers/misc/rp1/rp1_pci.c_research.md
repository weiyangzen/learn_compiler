# Research: sources/linux/drivers/misc/rp1/rp1_pci.c

## Purpose
Initializes the Raspberry Pi RP1 PCIe endpoint, creates an IRQ domain over its MSI-X vectors, and populates child devices from the device tree.

## Important APIs/Data Structures
`struct rp1_dev` stores the PCI device, IRQ domain, per-hwirq PCI IRQ data, BAR1 mapping, and level-triggered flags. IRQ chip callbacks mask/unmask MSI vectors and configure edge/level behavior through RP1 MSI-X config registers.

## Control Flow
Probe requires an OF node, allocates state, validates BAR1 size, enables the PCI device, maps BAR1, enables bus mastering, allocates exactly `RP1_INT_END` MSI-X vectors, creates a linear IRQ domain, maps each hwirq, installs `rp1_irq_chip`, and chains each PCI vector to `rp1_chained_handle_irq()`. It then calls `of_platform_default_populate()` for child devices. Remove depopulates children and unregisters interrupts.

## Dependencies
Depends on PCI, MSI-X, IRQ domains, chained IRQ handlers, OF platform population, and Raspberry Pi PCI IDs.

## Integration Points
Child drivers bind to DT nodes under the RP1 node after this PCI driver has configured the endpoint and interrupt routing. The chained handler translates PCI vector hwirq bits into domain IRQs and acknowledges level-triggered interrupts in RP1 registers.

## Risks
The driver requires exactly 61 MSI-X vectors; partial allocation fails. `rp1_irq_xlate()` stores PCI IRQ data during xlate, so mask/unmask depends on consumers having valid mappings. BAR1 size check is used as a firmware-running heuristic.

## Test/Build Signals
Runtime signals include successful MSI-X vector allocation, IRQ domain creation, child DT device population, correct edge/level IRQ handling, and clean removal with mappings disposed and vectors freed.
