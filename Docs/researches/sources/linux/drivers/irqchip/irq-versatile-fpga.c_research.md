# Research: sources/linux/drivers/irqchip/irq-versatile-fpga.c

## Purpose
This file supports ARM Versatile FPGA-based IRQ controllers. It can operate as a root interrupt controller or as a cascaded secondary controller, with valid-source masking and optional Versatile SIC pass-through configuration.

## Important APIs/Data Structures
`struct fpga_irq_data` stores MMIO base, valid IRQ mask, child domain, and count of used IRQs. Static `fpga_irq_devices` supports early registration without dynamic allocation. `fpga_chip` provides ack-as-mask, mask, unmask, and chip printing. `fpga_irqdomain_ops` maps valid hwirqs only.

## Control Flow
OF init maps registers, reads `clear-mask` and `valid-mask`, clears enabled IRQ/FIQ bits, maps an optional parent IRQ, and either sets the root handler or installs a chained handler. `fpga_irq_init()` creates a linear domain sized to the valid mask, pre-creates mappings for valid bits, and records the instance. Root handling loops over all registered controllers until no pending status remains; cascaded handling reads one controller status and dispatches each bit.

## Dependencies
The driver depends on OF address/IRQ helpers, ARM root IRQ handler registration, chained IRQ handling, irqdomain, and compile-time `CONFIG_VERSATILE_FPGA_IRQ_NR`.

## Integration Points
Compatible strings are `arm,versatile-fpga-irq` and `arm,versatile-sic`. The SIC variant writes `PIC_ENABLES` to allow selected pass-through interrupts.

## Risks
The static controller array must be large enough or additional controllers are ignored. Invalid hwirqs are rejected during mapping. Ack masks the interrupt, so child handlers must intentionally unmask when ready. A missing parent IRQ makes the controller root.

## Test/Build Signals
Build signal is early `IRQCHIP_DECLARE`. Runtime validation includes root and cascaded modes, valid-mask filtering, SIC pass-through enablement, and handling of empty status on cascaded IRQs.
