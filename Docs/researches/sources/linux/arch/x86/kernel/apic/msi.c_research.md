# Research: sources/linux/arch/x86/kernel/apic/msi.c

## Purpose
`msi.c` provides x86 APIC-side support for MSI/MSI-X, HPET MSI, and DMAR MSI interrupt domains. It adapts vector-domain routing to the MSI hierarchy and handles the tricky affinity-update path for non-remapped MSIs.

## Important APIs/data structures
- Global domain pointer: `x86_pci_msi_default_domain`.
- Affinity/update helpers: `irq_msi_update_msg()`, `msi_set_affinity()`.
- MSI-domain preparation: `x86_msi_prepare()`, `x86_init_dev_msi_info()`, `x86_vector_msi_parent_ops`.
- Domain constructors: `native_create_pci_msi_domain()`, `x86_create_pci_msi_domain()`.
- Compatibility entry point: `pci_msi_prepare()`.
- DMAR-specific objects: `dmar_msi_controller`, `dmar_msi_domain_ops`, `dmar_msi_domain_info`, `dmar_get_irq_domain()`, `dmar_alloc_hwirq()`, `dmar_free_hwirq()`.

## Control flow
- `native_create_pci_msi_domain()` marks the vector domain as an MSI parent when APIC support is active.
- Top-level MSI domain setup calls `x86_init_dev_msi_info()`, which specializes chip callbacks and flags based on the real parent bus token.
- Allocation flows through `x86_msi_prepare()`, which fills `msi_alloc_info_t` with x86-specific allocation types for MSI vs MSI-X.
- `msi_set_affinity()` asks the parent/vector domain for a new vector, then either directly updates the MSI message or performs a two-step local-CPU transition to avoid losing non-remapped interrupts during destination/vector migration.
- DMAR support lazily creates a dedicated MSI domain parented by `x86_vector_domain`.

## Dependencies
- Depends on `vector.c` data (`irqd_cfg()`, `x86_vector_domain`, vector-lock helpers, IRR checks) and on `apic.c` MSI composition through `__irq_msi_compose_msg()`.
- Integrates with generic MSI/irqdomain infrastructure, PCI, HPET, DMAR, irq-remapping, and Xen MSI restore logic.

## Integration points
- PCI MSI/MSI-X setup on x86 runs through this file.
- IO-APIC interrupt-remapping paths can parent through MSI-like domains composed by the generic IRQ hierarchy.
- DMAR interrupt allocation consumers use `dmar_alloc_hwirq()` and `dmar_free_hwirq()`.

## Risks
- `msi_set_affinity()` is race-sensitive by design; it explicitly handles stray interrupts during non-atomic MSI address/data updates.
- The code distinguishes remapped vs non-remapped MSIs and maskable vs non-maskable behavior; collapsing those cases would break migration safety.
- Domain bus-token assumptions are strict and guarded with `WARN_ON_ONCE()`.

## Test/build signals
- `CONFIG_DMAR_TABLE` gates DMAR-specific functionality.
- The move-safe affinity path emits warnings for impossible local-CPU assumptions and retriggers if a transitional vector is seen pending in IRR.
