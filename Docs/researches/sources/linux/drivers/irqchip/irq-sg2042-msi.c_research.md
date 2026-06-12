# Research: sources/linux/drivers/irqchip/irq-sg2042-msi.c

## Purpose
This file implements the Sophgo SG2042/SG2044 MSI controller as a platform irqchip. It builds a parent MSI interrupt domain above an existing PLIC domain, allocates MSI vectors from a bitmap, composes device MSI messages, and forwards interrupt lifecycle operations to the parent interrupt controller.

## Important APIs/Data Structures
`struct sg204x_msi_chipdata` stores the clear register mapping, physical doorbell address, MSI vector base/count/type, allocation bitmap, mutex, and per-SoC chip information. `struct sg204x_msi_chip_info` selects the middle `irq_chip` and MSI parent ops for SG2042 versus SG2044. `sg204x_msi_middle_domain_ops` provides `.alloc`, `.free`, and MSI domain selection. `sg2042_msi_parent_ops` and `sg2044_msi_parent_ops` define required/supported MSI flags; SG2044 additionally supports multi-MSI and MSI-X.

## Control Flow
`sg2042_msi_probe()` maps the `clr` resource, reads the `doorbell` resource, parses `msi-ranges`, locates the PLIC parent domain, initializes the MSI bitmap, and calls `sg204x_msi_init_domains()`. Allocation finds a free bitmap region, allocates one parent interrupt per vector with `irq_domain_alloc_irqs_parent()`, sets parent type, and installs the middle irqchip. Freeing releases parent IRQs and bitmap regions. Ack and MSI message composition differ by SoC: SG2042 uses a single doorbell word with bit data, while SG2044 offsets doorbell words by vector group and writes vector bit index as data.

## Dependencies
The driver depends on platform device matching, firmware properties (`msi-ranges`), named MMIO resources (`clr`, `doorbell`), a matching PLIC irq domain, generic MSI library helpers, and Linux irqdomain/MSI infrastructure.

## Integration Points
Compatible strings `sophgo,sg2042-msi` and `sophgo,sg2044-msi` select chip data. The created MSI parent domain is associated with the device fwnode and connects PCI MSI consumers to the PLIC parent.

## Risks
Incorrect `msi-ranges` parsing can map the wrong PLIC hwirqs or trigger type. Bitmap allocation uses power-of-two regions via `get_count_order()`, so multi-vector requests may consume rounded regions. Doorbell/clear register semantics are SoC-specific; mixing SG2042 and SG2044 match data would silently generate wrong MSI messages.

## Test/Build Signals
This is built through `builtin_platform_driver(sg2042_msi_driver)`. Useful validation signals are successful domain creation, correct PLIC parent discovery, MSI allocation/free under multi-vector requests, and PCI MSI/MSI-X probing on SG2044.
