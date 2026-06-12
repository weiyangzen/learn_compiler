# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_irq.h

## Purpose
`ice_irq.h` defines the ICE interrupt tracking structures and declares the public interrupt allocation APIs used by PF, RDMA, and SR-IOV code.

## Important APIs/Data Structures
- `struct ice_irq_entry` records a vector `index` and whether it was dynamically allocated.
- `struct ice_irq_tracker` owns the xarray of allocated entries plus total and static vector counts.
- `struct ice_virt_irq_tracker` owns the VF virtual-vector bitmap, entry count, and PF-relative base index.
- Public APIs: `ice_init_interrupt_scheme()`, `ice_clear_interrupt_scheme()`, `ice_alloc_irq()`, `ice_free_irq()`, `ice_virt_get_irqs()`, and `ice_virt_free_irqs()`.

## Control Flow
No runtime control flow exists in the header. The data structures are populated and consumed by `ice_irq.c`.

## Dependencies
- Uses Linux xarray through `struct xarray`.
- Uses `struct msi_map` from PCI/MSI support in function prototypes.
- Depends on `struct ice_pf` declarations from including ICE code.

## Integration Points
- Stored as fields inside `struct ice_pf`.
- Called by queue setup, auxiliary RDMA code, and VF/SR-IOV resource-management code.
- The `base` field in `ice_virt_irq_tracker` documents that VF vector indices are PF-relative for registers such as `GLINT_VECT2FUNC` and `GLINT_DYN_CTL`.

## Risks
- The `dynamic` flag controls whether `pci_msix_free_irq()` is required. Misclassifying entries can leak or incorrectly free vectors.
- `num_static` and `num_entries` define allocation bounds; bad initialization can let dynamic and static ranges overlap.
- Virtual IRQ bitmap callers must pass indices relative to `base` semantics expected by `ice_virt_free_irqs()`.

## Test/Build Signals
- Header builds validate availability of xarray and MSI map types.
- Runtime tests are indirect through successful interrupt scheme initialization, IRQ allocation/free, and VF vector assignment.
