# Research: sources/linux/drivers/parisc/gsc.c

## Purpose
`gsc.c` provides shared interrupt and setup helpers for PA-RISC GSC ASICs and related bus adapters such as LASI, ASP, and Wax. It allocates transaction-based CPU IRQs, demultiplexes ASIC interrupt request bits, maps local ASIC IRQ lines to Linux IRQs, and initializes common ASIC state.

## Important APIs/Data Structures
- `gsc_alloc_irq()` and `gsc_claim_irq()` allocate or claim transaction IRQs and fill `struct gsc_irq`.
- `gsc_asic_intr()` is the common interrupt demultiplexer that reads `OFFSET_IRR` and dispatches each pending local bit.
- `gsc_asic_interrupt_type` masks/unmasks local ASIC interrupt bits through `OFFSET_IMR`.
- `gsc_assign_irq()`, `gsc_asic_assign_irq()`, and `gsc_find_local_irq()` manage local-to-global IRQ mappings.
- `gsc_fixup_irqs()` walks children and lets an ASIC-specific callback assign child IRQs.

## Control Flow
ASIC drivers allocate a transaction IRQ with `gsc_alloc_irq()`, request it with `gsc_asic_intr()` as the handler, program the ASIC interrupt address register, then call `gsc_common_setup()`. Child IRQ assignment runs through `gsc_fixup_irqs()`, which recursively handles faulty topology devices and invokes an ASIC-specific chooser. At interrupt time, `gsc_asic_intr()` reads pending bits, looks up each bit in `global_irq[]`, and invokes `generic_handle_irq()`.

## Dependencies
The implementation depends on PA-RISC transaction IRQ helpers (`txn_alloc_irq`, `txn_alloc_addr`, `txn_alloc_data`, `txn_claim_irq`, affinity helpers), generic IRQ APIs, GSC MMIO accessors, and the PA-RISC device tree.

## Integration Points
`lasi.c` uses these helpers directly for LASI initialization and child interrupt assignment. Other GSC-style ASIC drivers can share the same `struct gsc_asic` layout and demultiplexer. `gsc_common_setup()` also reserves a 1 MB memory range around the ASIC HPA for resource visibility.

## Risks
`gsc_asic_mask_irq()` and `gsc_asic_unmask_irq()` assume `gsc_find_local_irq()` returns a valid bit; if the IRQ was not mapped, shifting by `NO_IRQ` would be invalid. Debug prints reference `imr` before assignment, though compiled out unless debug is enabled. The static IRQ allocator in `gsc_assign_irq()` is simple and global, so exhaustion returns `NO_IRQ` without recovery.

## Test/Build Signals
Build coverage comes from PA-RISC GSC ASIC drivers. Runtime signals include successful transaction IRQ allocation, child devices receiving nonzero IRQs, interrupts toggling IMR bits correctly, and SMP affinity updates reprogramming `OFFSET_IAR` on non-ASP ASICs.
