# Research: sources/linux/drivers/irqchip/irq-renesas-rzt2h.c

## Purpose
This driver supports the Renesas RZ/T2H ICU as a hierarchical interrupt controller and exports a DMA request selection helper for other Renesas drivers.

## Important APIs/data structures
- `struct rzt2h_icu_priv` stores non-secure and secure MMIO bases, parent fwspecs, and a raw spinlock.
- `rzt2h_icu_register_dma_req()` programs DMAC request select registers and is exported with `EXPORT_SYMBOL_GPL()`.
- `rzt2h_icu_irq_to_offset()` selects the secure or non-secure register space for configurable IRQ/SEI lines.
- `rzt2h_icu_alloc()` installs the ICU chip and forwards allocation to the cached parent fwspec.

## Control flow
Init finds the parent domain, allocates private state, maps two register spaces, parses all parent interrupts, enables runtime PM, resumes the device, and creates a hierarchical domain. IRQ allocation translates two-cell child specifiers, sets the hwirq/chip, and allocates the parent. Type setting programs `PORTNF_MD` for IRQn and SEI ranges and normalizes parent type to rising edge or high level; other interrupt ranges accept rising edge only.

## Dependencies
The file depends on OF platform irqchip probing, hierarchical IRQ domains, PM runtime, reset/clock-managed platform state from the parent device, raw spinlocks, and the public `irq-renesas-rzt2h.h` helper declaration.

## Integration points
The driver matches `renesas,r9a09g077-icu`. Child devices use the ICU domain for 33 local interrupt sources, while DMAC users can call `rzt2h_icu_register_dma_req()` with a platform device pointer to configure request routing.

## Risks
No explicit bounds check is performed on `hwirq` before indexing `priv->fwspec[hwirq]` in allocation, so malformed firmware specifiers rely on parent translation and DT correctness. Secure and non-secure register ranges have different offsets; wrong hwirq classification would program the wrong register block. Runtime PM is resumed and not released on success in this init path.

## Test/build signals
Build should include the exported header user and irqchip platform driver macros. Runtime signals are successful mapping of both MMIO resources, parsed parent fwspecs for all ICU sources, type-setting acceptance only for supported modes, and correct DMAC request selection writes.
