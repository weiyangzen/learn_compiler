# Research: sources/linux/drivers/irqchip/irq-renesas-rzg2l.c

## Purpose
This file implements the Renesas RZ/G2L, RZ/G3L, and RZ/Five IRQC. It handles NMI, external IRQ pins, TINT GPIO interrupts, shared IRQ/TINT muxing, and suspend/resume register restoration.

## Important APIs/data structures
- `struct rzg2l_irqc_priv` stores global driver state, MMIO base, parent fwspec array, irq chip variants, locks, hardware-info, and shared IRQ use bitmap.
- `struct rzg2l_hw_info` describes IRQ counts, TINT start, shared IRQ count, and optional TINT source lookup table.
- `rzg2l_irqc_alloc()` chooses NMI, IRQ, or TINT chips and allocates the matching parent interrupt.
- `rzg2l_irqc_irq_suspend()` and `rzg2l_irqc_irq_resume()` save and restore IRQC configuration through syscore ops.

## Control flow
Probe finds the parent domain, allocates singleton private state, maps registers, parses all parent interrupts into fwspec entries, deasserts reset, enables runtime PM, initializes locking, creates a hierarchical domain, and registers syscore callbacks. Allocation decodes two-cell child specifiers; TINT requests can encode both hwirq and GPIO interrupt number in one value. Shared IRQ slots are reserved atomically and program `INTTSEL` to select IRQ or TINT ownership.

## Dependencies
The driver depends on hierarchical IRQ domains, OF irq parsing, reset controls, PM runtime, syscore operations, raw spinlocks, and parent irqchip operations. It also uses bitfield helpers for TINT source and trigger programming.

## Integration points
`IRQCHIP_PLATFORM_DRIVER` matches `renesas,rzg2l-irqc`, `renesas,r9a08g046-irqc`, and `renesas,r9a07g043f-irqc`. The RZ/Five path uses alternate chips that explicitly mask/unmask local interrupt enable bits before delegating to parent state.

## Risks
The driver uses a global `rzg2l_irqc_data`, so multiple instances are not supported. TINT hwirq encoding and shared IRQ ownership are easy to misuse from child controllers. Syscore restore must replay register state accurately across suspend because interrupt configuration is hardware stateful.

## Test/build signals
Runtime signals include successful reset deassertion and PM resume, parsed parent fwspecs for all local hwirqs, correct NMI/IRQ/TINT trigger programming, `-EBUSY` for duplicate shared IRQ use, and restored interrupt behavior after system suspend/resume.
