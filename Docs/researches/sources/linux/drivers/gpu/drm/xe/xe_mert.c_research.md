# Research: sources/linux/drivers/gpu/drm/xe/xe_mert.c

## Purpose
`xe_mert.c` manages MERT-related interrupt state, especially invalidation of the MERT LMTT TLB and handling of MERT CAT error interrupts.

## Important APIs/Data Structures
Public APIs are `xe_mert_init_early()`, `xe_mert_invalidate_lmtt()`, and `xe_mert_irq_handler()`. State lives in `struct xe_mert` embedded in the root tile and contains a spinlock, a `tlb_inv_triggered` flag, and a completion.

## Control Flow
Early initialization sets up the lock and completion. `xe_mert_invalidate_lmtt()` asserts MERT support, takes the lock, triggers invalidation by writing `MERT_TLB_INV_DESC_A_VALID` if no invalidation is already outstanding, releases the lock, and waits up to `HZ / 4` for completion.

`xe_mert_irq_handler()` checks the `SOC_H2DMEMINT_IRQ` master bit, handles CAT errors, and completes pending invalidation when hardware clears the valid bit. CAT error handling reads and clears `MERT_TLB_CT_INTR_ERR_ID_PORT`, decodes VFID and code, wedges the device for unmapped GGTT or unknown errors, and logs LMTT faults as SR-IOV debug.

## Dependencies
The file depends on MERT and IRQ register definitions, Xe device/tile helpers, MMIO access, SR-IOV logging, completions, and spinlocks.

## Integration Points
`xe_lmtt.c` calls `xe_mert_invalidate_lmtt()` after GT TLB invalidation on devices with MERT and root tile LMTT. `xe_irq.c` calls `xe_mert_irq_handler()` from the root tile interrupt path.

## Risks
Invalidation completion depends on an interrupt clearing the descriptor valid bit; missing IRQ delivery causes `-ETIMEDOUT`. CAT errors can wedge the device, so false decoding or stale error registers are high impact. The code assumes MERT lives on the root tile.

## Test/Build Signals
Runtime signals include successful invalidation completion before timeout, no unexpected CAT errors, and correct interrupt handling on `SOC_H2DMEMINT_IRQ`. Builds require MERT register definitions and PCI IOV paths for the public API in the header.
