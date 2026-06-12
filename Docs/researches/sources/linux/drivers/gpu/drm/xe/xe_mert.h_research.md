# Research: sources/linux/drivers/gpu/drm/xe/xe_mert.h

## Purpose
`xe_mert.h` defines MERT state and exposes the MERT interrupt and LMTT invalidation API.

## Important APIs/Data Structures
`struct xe_mert` contains a spinlock protecting TLB invalidation status, a `tlb_inv_triggered` flag, and a completion object. Under `CONFIG_PCI_IOV`, the header declares `xe_mert_init_early()`, `xe_mert_invalidate_lmtt()`, and `xe_mert_irq_handler()`. Without PCI IOV it provides only a no-op IRQ handler stub.

## Control Flow
Root-tile setup initializes the state early. LMTT code triggers invalidation and waits on completion. IRQ dispatch calls the handler to process CAT errors and complete invalidations.

## Dependencies
The header includes Linux completion, spinlock, and types definitions, and forward-declares `struct xe_device`.

## Integration Points
`struct xe_tile` embeds `struct xe_mert`. The LMTT manager and global IRQ dispatcher are the primary consumers.

## Risks
Only the IRQ handler is stubbed when PCI IOV is disabled. Code calling the initialization or invalidation functions must be compiled in PCI IOV paths. Callers must ensure the target device actually has MERT support before invalidation.

## Test/Build Signals
PCI IOV builds should link all functions from `xe_mert.c`; non-IOV builds can still compile IRQ paths through the no-op handler. Runtime tests should verify completion signaling through MERT IRQs.
