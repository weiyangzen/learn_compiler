# Research: sources/linux/arch/arm/mach-omap2/prcm-common.h

## Purpose
This header is the shared PRCM vocabulary for OMAP2+ SoCs. It centralizes module offsets, common register-bit definitions, and the generic data structures used by PRM/CM initialization and PRCM interrupt handling.

## Important APIs/data structures
- `struct omap_prcm_irq` describes one named PRCM event bit and whether it is priority-handled.
- `struct omap_prcm_irq_setup` packages chained-interrupt configuration, register offsets, saved masks, and SoC callbacks.
- `struct omap_domain_base` holds mapped PRCM/PRM base virtual and physical addresses.
- `struct omap_prcm_init_data` carries DT-discovered mapping metadata, init callback, feature flags, and device-instance offsets.
- `OMAP_PRCM_IRQ(name, offset, priority)` is the convenience macro used by SoC-specific PRM files to define event tables.

## Control flow
The file is declarative rather than executable. SoC-specific PRM code fills `omap_prcm_irq_setup` and `omap_prcm_init_data`, then `prm_common.c` consumes those descriptions to map device-tree resources, initialize low-level backends, and install the chained PRCM interrupt handler.

## Dependencies
- Includes `<linux/delay.h>` for timeout-related consumers of the shared macros.
- Used by PRM, CM, PRCM-MPU, and power-management code across OMAP2/3/4/5/AM/DRA variants.

## Integration points
- `prm_common.c` depends on `struct omap_prcm_irq_setup`, `struct omap_prcm_init_data`, and `OMAP_PRCM_IRQ`.
- `prm*.c` and `cm*.c` files reuse the shared module offsets and bit definitions.
- PRCM MPU accessors and partition initializers reuse `struct omap_domain_base`.

## Risks
- Many macros encode raw offsets and bit positions; any SoC mismatch causes silent register corruption.
- Shared bit definitions span multiple OMAP generations, so callers must choose SoC-correct subsets.
- Negative module offsets such as OMAP3430 IVA2 require careful handling in initial mapping code.

## Test/build signals
- Build signal is primarily compile-time: the header is included widely by PRM/CM source.
- Runtime signal comes indirectly from successful PRCM interrupt setup, base-address initialization, and power/reset register access in dependent files.
