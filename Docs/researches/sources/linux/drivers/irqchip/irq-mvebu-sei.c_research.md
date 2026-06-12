# Research: sources/linux/drivers/irqchip/irq-mvebu-sei.c

## Purpose
This driver supports the Marvell AP806 SEI controller. It provides a root SEI interrupt domain, a wired AP domain for level-high interrupts, and a platform MSI parent domain for CP edge-rising interrupts.

## Important APIs/Data Structures
`struct mvebu_sei_caps` defines AP and CP hwirq ranges. `struct mvebu_sei` stores device, MMIO base/resource, root/AP/CP domains, capability data, CP MSI bitmap and mutex, and mask-register lock. Chips include root `mvebu_sei_irq_chip`, AP child chip, and CP MSI child chip with MSI compose support.

## Control Flow
`mvebu_sei_probe()` maps registers, reads capabilities, parses the top-level SPI parent, creates the root nexus domain, creates the AP wired hierarchy, creates the CP MSI parent domain, resets cause/mask registers, and chains the top-level handler. The cascade handler scans two cause registers and forwards active SEI hwirqs to the root domain. AP allocation translates direct hwirqs, offsets them by `ap_range.first`, allocates a parent root IRQ, and installs level handling. CP allocation reserves one bitmap bit, offsets by `cp_range.first`, allocates a parent root IRQ, and installs edge handling plus MSI message composition to `GICP_SET_SEI_OFFSET`.

## Dependencies
It depends on OF platform probing, chained IRQ helpers, hierarchical irqdomains, MSI parent-domain helpers, `irq-msi-lib`, MMIO accessors, and capability data from OF match entries.

## Integration Points
The builtin platform driver matches `"marvell,ap806-sei"`. AP consumers use the wired domain; CP/platform MSI users discover the generic MSI parent through `MATCH_PLATFORM_MSI`.

## Risks
CP allocation supports only single IRQ requests. Root `irq_set_affinity` deliberately returns `-EINVAL`. The root domain allocation directly trusts `fwspec->param[0]`; AP/CP domains are responsible for range discipline. Mask register access requires locking to avoid lost updates.

## Test/Build Signals
Signals include root/AP/CP domain creation, cascade scanning of both cause registers, AP level-high type enforcement, CP edge-rising type enforcement, MSI compose data offset by CP range, and bitmap release on free.
