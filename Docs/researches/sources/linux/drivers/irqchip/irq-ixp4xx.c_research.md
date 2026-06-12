# Research: sources/linux/drivers/irqchip/irq-ixp4xx.c

## Purpose
This file implements the Intel IXP4xx primary interrupt controller, supporting 32-line and 64-line SoC variants and acting as a hierarchical domain suitable for GPIO irqchip children.

## Important APIs/Data Structures
`struct ixp4xx_irq` stores controller base, variant flag, embedded irqchip, and irqdomain. The global `ixirq` is the single controller instance. `ixp4xx_irqdomain_ops` provides fwspec translation, allocation, and common free handling.

## Control Flow
OF init maps registers, detects whether the compatible is a 64-line IXP43x/45x/46x variant, disables and routes all sources to IRQ rather than FIQ, configures the embedded irqchip, creates a linear irqdomain, and installs the top-level IRQ handler. The handler reads lower IRQ pending state and, for 64-line variants, upper pending state, then dispatches each set bit through the domain.

## Dependencies
The driver depends on ARM exception handling, OF address parsing, irqdomain hierarchy APIs, raw MMIO access, and IXP4xx register layout. It includes GPIO irqchip headers because downstream GPIO interrupt support relies on hierarchical composition.

## Integration Points
`IRQCHIP_DECLARE()` entries bind `intel,ixp42x-interrupt`, `intel,ixp43x-interrupt`, `intel,ixp45x-interrupt`, and `intel,ixp46x-interrupt`. Child GPIO irqchips can layer beneath this controller through the hierarchical domain.

## Risks
All interrupts are treated as level-high; other trigger types are rejected. The handler has no explicit ack because level sources must clear at the device. The 64-line path depends on correct compatible detection and register availability. There is only one static instance.

## Test/Build Signals
Build signals include ARM IXP4xx, OF, and irqdomain support. Runtime signals include successful top-level handler installation, correct dispatch from lower and upper pending registers, and rejection of non-level-high trigger requests.
