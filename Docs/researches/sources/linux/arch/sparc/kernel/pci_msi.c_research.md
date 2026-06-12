# Research: sources/linux/arch/sparc/kernel/pci_msi.c

## Purpose
Implements the common sparc64 MSI framework shared by controller-specific MSI backends. It handles queue IRQ servicing, MSI number allocation, Linux IRQ creation/destruction, OF property parsing, and queue bring-up via controller-specific ops.

## Important APIs/data structures
- `sparc64_msiq_interrupt()`: generic MSI queue interrupt handler.
- `pick_msiq()`: round-robin event-queue selection using `pbm->msiq_rotor`.
- `alloc_msi()` / `free_msi()`: bitmap-backed MSI number management.
- `msi_irq`: Linux IRQ chip for PCI MSI interrupts.
- `sparc64_setup_msi_irq()` / `sparc64_teardown_msi_irq()`: PBM callbacks installed into `struct pci_pbm_info` for PCI core MSI setup and teardown.
- `msi_bitmap_alloc()` / `msi_table_alloc()`: allocate per-PBM MSI bookkeeping (`msi_bitmap`, `msiq_irq_cookies`, `msi_irq_table`).
- `bringup_one_msi_queue()` / `sparc64_bringup_msi_queues()`: instantiate queue IRQs with affinity.
- `sparc64_pbm_msi_init()`: top-level initialization entry exported in `pci_impl.h`.

## Control flow
- Controller probe code calls `sparc64_pbm_msi_init(pbm, ops)` after populating OF state and queue/MMIO capabilities.
- `sparc64_pbm_msi_init()` reads OF properties such as `#msi-eqs`, `msi-eq-size`, `msi-ranges`, `msi-address-ranges`, allocates software tables, delegates queue-memory allocation to `ops->msiq_alloc()`, and requests one Linux IRQ per queue via `bringup_one_msi_queue()`.
- When a device later requests MSI, `sparc64_setup_msi_irq()` allocates a Linux IRQ, picks an MSI number and queue, calls `ops->msi_setup()`, records the mapping in `msi_irq_table`, and programs the PCI MSI message.
- Queue interrupts arrive at `sparc64_msiq_interrupt()`, which loops with `ops->get_head()`, `ops->dequeue_msi()`, `generic_handle_irq()`, and `ops->set_head()`.
- Teardown reverses the mapping using `ops->msi_teardown()`, bitmap free, and `irq_free()`.

## Dependencies
- `pci_impl.h` interfaces, Linux IRQ core, PCI MSI helpers, OF properties, NUMA affinity helpers.
- Controller backends from `pci_fire.c` and `pci_sun4v.c`.

## Integration points
- Installs `pbm->setup_msi_irq` and `pbm->teardown_msi_irq`, connecting PBMs to the generic PCI MSI subsystem.
- Consumes controller-specific `sparc64_msiq_ops`.
- Uses OF node properties owned by the platform firmware description.

## Risks
- Initialization failure falls back to “No MSI support” without propagating detailed reasons to callers.
- `teardown_msi_irq()` does a linear search of `msi_irq_table`; corruption or duplication would be hard to diagnose.
- Failed `request_irq()` during queue bring-up returns immediately but does not unwind any already-requested queue IRQs in this file.
- Queue servicing assumes backend dequeue logic clears entries and advances heads correctly; backend bugs surface as stuck or noisy interrupts.

## Test/build signals
- Successful initialization prints queue counts, MSI ranges, and queue RAM addresses.
- MSI functionality depends on controller backend correctness and `CONFIG_PCI_MSI`.
- No unit tests are present; operational validation comes from device MSI enablement and queue interrupt delivery.
