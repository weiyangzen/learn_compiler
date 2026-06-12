# Research: sources/linux/include/linux/irqchip/arm-gic-common.h

## Purpose
This header provides shared ARM GIC definitions that are common across GIC versions, currently the default distributor interrupt priority and GICv2m MSI initialization hook.

## Important APIs and Data Structures
`GICD_INT_DEF_PRI` defines the default interrupt priority value `0xa0`. `gicv2m_init()` initializes GICv2m MSI frames from a parent fwnode, parent IRQ domain, and distributor base.

## Control Flow
GIC setup code can call `gicv2m_init()` after establishing the parent interrupt domain and distributor mapping to add MSI support.

## Dependencies
The header forward-declares `struct irq_domain` and `struct fwnode_handle` and uses `void __iomem *` for MMIO base addresses.

## Integration Points
It integrates ARM GIC interrupt controllers with the generic IRQ domain and MSI infrastructure.

## Risks
The default priority must remain consistent with GIC priority masking assumptions. `gicv2m_init()` requires a valid MMIO distributor base and correct firmware node.

## Test/Build Signals
Build signals come from ARM GIC and GICv2m MSI users. Runtime tests should verify MSI domain creation and interrupt priority programming on GICv2m-capable platforms.
