# Research: sources/linux/drivers/irqchip/irq-sni-exiu.c

## Purpose
This file implements the Socionext SynQuacer External Interrupt Unit (EXIU), a 32-line hierarchical interrupt controller that fronts a parent interrupt controller, usually a GIC, and adds polarity/edge/level control plus local latching.

## Important APIs/Data Structures
`struct exiu_irq_data` stores the MMIO base and SPI base. `exiu_irq_chip` provides ack, EOI, enable, mask, unmask, type setting, and parent affinity forwarding. `exiu_domain_ops` translates DT or ACPI fwspecs, allocates child IRQs, and forwards allocation to the parent domain.

## Control Flow
DT init or ACPI probe calls `exiu_init()`, which reads `socionext,spi-base`, maps registers, clears pending requests, and masks all lines. The hierarchical domain maps child hwirqs to parent interrupts. `exiu_irq_set_type()` programs EILVL/EIEDG for polarity and edge selection, updates the Linux handler to fasteoi or fasteoi-ack, clears latched state, then programs the parent as level-high.

## Dependencies
The driver depends on irqdomain hierarchy APIs, parent irq domains, GIC DT binding constants for DT translation, firmware property access, and platform/ACPI probing for non-DT systems.

## Integration Points
DT uses `socionext,synquacer-exiu` through `IRQCHIP_DECLARE`. ACPI uses HID `SCX0008` through a builtin platform driver. Parent fwspecs are GIC-style for DT, while ACPI translation adjusts the parent interrupt number from `spi_base`.

## Risks
`spi_base` is critical; wrong firmware values misroute all child interrupts. Level interrupts must be cleared during EOI or they remain latched. The implementation assumes one interrupt per allocation and uses parent level-high regardless of requested child polarity.

## Test/Build Signals
Build signals include both DT early init and conditional ACPI builtin driver code. Runtime signals include successful domain creation, correct forwarding of all 32 lines, and trigger-mode tests for level low/high and edge falling/rising.
