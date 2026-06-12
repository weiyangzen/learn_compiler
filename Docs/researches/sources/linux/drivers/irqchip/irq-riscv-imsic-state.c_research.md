# Research: sources/linux/drivers/irqchip/irq-riscv-imsic-state.c

## Purpose
This file owns the global and per-CPU IMSIC state machine: parsing firmware geometry, managing local enable/pending state, allocating MSI vectors, synchronizing remote CPUs, and exposing global IMSIC configuration.

## Important APIs/data structures
- Global `struct imsic_priv *imsic` is the singleton state shared by early and platform IMSIC code.
- `__imsic_eix_update()` updates IMSIC EIE/EIP registers through indirect CSR access.
- `imsic_vector_alloc()`, `imsic_vector_free()`, `imsic_vector_mask()`, and `imsic_vector_unmask()` manage per-CPU vector IDs.
- `imsic_setup_state()` parses DT or ACPI resources and initializes global, local, and matrix allocator state.

## Control flow
State setup rejects duplicate IMSIC instances and systems without AIA, allocates global state, parses firmware for MMIO pages, hart indexes, guest files, group/index bit geometry, and number of IDs, maps MMIO pages, initializes per-CPU local state, and creates the IRQ matrix. Vector masking/unmasking updates local state under per-CPU locks and marks dirty bits. Local sync applies dirty enable state, completes affinity moves, and re-injects pending interrupts when a move raced with MSI delivery.

## Dependencies
The implementation depends on RISC-V AIA CSRs, OF and ACPI parsing helpers, per-CPU allocation, IRQ matrix allocation, timers for remote synchronization, raw spinlocks, MSI MMIO page geometry from `riscv-imsic.h`, and SMP CPU state.

## Integration points
`irq-riscv-imsic-early.c` calls `imsic_setup_state()` before installing the chained handler. `irq-riscv-imsic-platform.c` uses vector allocation, message composition, and debug helpers. APLIC MSI mode reads `imsic_get_global_config()` to program APLIC MSI target address fields.

## Risks
The singleton design intentionally rejects multiple IMSIC instances. Indirect CSR access assumes callers have local IRQs disabled as documented in `__imsic_eix_update()`. Vector move logic is subtle because it must preserve pending interrupts across non-atomic MSI target updates.

## Test/build signals
Expected signals are successful setup logs from the platform layer, allocated per-CPU vector tables, correct enable/pending CSR changes on mask and unmask, stable interrupt delivery during affinity moves, and debug summaries matching allocated/free vector counts.
