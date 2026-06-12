# Research: sources/linux/drivers/irqchip/irq-renesas-rzv2h.c

## Purpose
This file implements the Renesas RZ/V2H, RZ/V2N, and RZ/G3E ICU. It covers NMI, IRQ, TINT, software CA55 interrupts, error interrupts, DMA request routing, and suspend/resume state.

## Important APIs/data structures
- `struct rzv2h_icu_priv` is the global private state with MMIO base, parent fwspecs, hardware info, lock, and saved register cache.
- `struct rzv2h_hw_info` supplies TINT mapping and ECC error register ranges for each SoC variant.
- `rzv2h_icu_alloc()` selects the correct irq chip for NMI, IRQ, TINT, CA55 software interrupt, or error interrupt hwirqs.
- `rzv2h_icu_error_irq()` logs and clears bus, ECC, and IP/CA55 error status.

## Control flow
Common probe maps registers, parses all parent interrupts, deasserts reset, enables runtime PM, creates a hierarchical domain, stores hardware info, registers syscore state handling, then creates internal mappings for CA55 software interrupts and the ICU error interrupt. TINT allocation decodes GPIO interrupt and hwirq fields from the child specifier. IRQ/TINT/NMI type callbacks program local trigger registers and then delegate normalized parent types.

## Dependencies
The file depends on hierarchical IRQ domains, OF irq parsing, PM runtime, reset controls, syscore ops, `CONFIG_GENERIC_IRQ_INJECTION` for optional software interrupts, and parent irqchip state/affinity helpers.

## Integration points
`IRQCHIP_PLATFORM_DRIVER` matches `renesas,r9a09g047-icu`, `renesas,r9a09g056-icu`, and `renesas,r9a09g057-icu`. It also exports `rzv2h_icu_register_dma_req()` for DMAC request routing and creates Linux IRQ mappings for internal error/software interrupt lines.

## Risks
Like other Renesas ICU drivers here, it uses singleton global state and is not multi-instance safe. Error interrupt handling clears broad status groups and only logs warnings. TINT source selection differs by SoC field width and lookup table, making firmware encoding mistakes hard to diagnose.

## Test/build signals
Runtime signals include successful parent fwspec parsing for all ICU hwirqs, created mappings for CA55 software interrupts when injection is enabled, requested ICU error IRQ, correct bus/ECC/IP error clearing, working TINT GPIO routing, and preserved configuration after suspend/resume.
