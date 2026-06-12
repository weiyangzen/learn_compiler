# Research: sources/linux/drivers/irqchip/irq-or1k-pic.c

## Purpose
This file implements the OpenRISC 1000 CPU-local programmable interrupt controller used as the root interrupt domain for OR1K systems. It supports generic level, generic edge, and OR1200-compatible PIC behavior.

## Important APIs/data structures
- `struct or1k_pic_dev` packages an `irq_chip`, the Linux flow handler to use, and status flags applied during IRQ mapping.
- `or1k_pic_mask()`, `or1k_pic_unmask()`, `or1k_pic_ack()`, and OR1200-specific ack helpers manipulate `SPR_PICMR` and `SPR_PICSR`.
- `or1k_pic_handle_irq()` is installed with `set_handle_irq()` and dispatches pending hardware bits through `generic_handle_domain_irq()`.
- `or1k_map()` binds hwirqs to the selected chip and flow handler.

## Control flow
Initialization disables all PIC sources, creates a 32-entry linear root domain, and installs the top-level exception IRQ handler. At interrupt entry, `pic_get_irq()` scans `SPR_PICSR`; each pending source is passed to the root domain. On SMP builds, `or1k_irq_flow_handler()` chooses `handle_percpu_devid_irq()` for IRQs requested as per-CPU and otherwise delegates to the configured edge or level handler.

## Dependencies
The driver depends on OpenRISC special-purpose register accessors, OF irqchip discovery, Linux IRQ domains, and generic IRQ flow handlers. It is registered through `IRQCHIP_DECLARE()` compatible strings.

## Integration points
The PIC is the root CPU interrupt controller, so child devices reference this domain directly through one-cell interrupt specifiers. Compatible strings select the OR1200 latch-clearing quirk or the explicit level/edge variants.

## Risks
`or1k_pic_init()` does not check `irq_domain_create_linear()` before installing the handler, so allocation failure would leave a broken root IRQ path. The edge variant sets `IRQ_LEVEL`, which may be intentional legacy behavior but is surprising. OR1200 uses inverted latch clearing, so applying the wrong compatible string can leave interrupts stuck.

## Test/build signals
Build requires OpenRISC IRQ support and OF irqchip initialization. Runtime signals are successful boot with the compatible PIC node, correct interrupt delivery from bit positions 0-31, and no stuck level IRQs after ack on OR1200 hardware.
