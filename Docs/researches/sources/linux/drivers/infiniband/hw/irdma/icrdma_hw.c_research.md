# Research: sources/linux/drivers/infiniband/hw/irdma/icrdma_hw.c

## Purpose
`icrdma_hw.c` adapts the common IRDMA core to generation 2 ice-based RDMA hardware. It defines PF register offsets, CQP field masks/shifts, interrupt operations, a gen2 stats map, and generation-specific capability flags/limits.

## Important APIs/Data Structures
- `icrdma_init_hw()` initializes a `struct irdma_sc_dev` for gen2.
- Static arrays `icrdma_regs`, `icrdma_masks`, and `icrdma_shifts` fill common register and bitfield tables.
- `icrdma_irq_ops` supplies AEQ/CEQ configuration and interrupt enable/disable callbacks.
- `icrdma_hw_stat_map` maps shared hardware stat indexes to gen2 packed-stat offsets and bit positions.

## Control Flow
`icrdma_init_hw()` maps each common register enum to an MMIO pointer at `dev->hw->hw_addr + offset`, sets VF FPM limits, copies shifts/masks, installs doorbell pointers and IRQ ops, sets page-size/stat/device-page limits, and enables gen2 features such as RTS AE and CQ resize.

`icrdma_ena_irq()` optionally applies CEQ interrupt moderation using `dev->ceq_itr`, then writes dynamic control with interrupt enable and clear-PBA bits. CEQ setup writes the common CEQ control register with cause enable, MSI-X index, and ITR index.

## Dependencies
The file includes `osdep.h`, `type.h`, and `icrdma_hw.h`. It relies on common `IRDMA_*` bit macros, `writel()`, `FIELD_PREP()`, and shared `irdma_cfg_aeq()`.

## Integration Points
`icrdma_if.c` configures gen2 PF state and calls common control initialization, which uses this hardware setup through the shared device-init layer. `hw.c` later consumes `dev->irq_ops`, doorbell pointers, register mappings, and hardware attributes.

## Risks
The common register enum order must match `icrdma_regs`. Interrupt writes treat non-gen1 vector indexes differently from gen1, so mixing generation state would target the wrong dynamic-control register. Packed stat offsets use both byte offset and bit shift; incorrect map entries corrupt exposed counters.

## Test/Build Signals
Build signals include missing ice/IRDMA register constants and enum-size mismatches. Runtime signals include successful gen2 probe, working CEQ/AEQ interrupts, valid CQP completion status reads, feature negotiation, and correct statistics values.
