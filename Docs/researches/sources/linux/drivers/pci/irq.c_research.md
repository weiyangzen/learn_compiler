# Research: sources/linux/drivers/pci/irq.c

## Purpose
This file implements generic PCI IRQ helper APIs for requesting/freeing device interrupt vectors, INTx swizzling and assignment, INTx masking/unmasking, and weak architecture hooks.

## Important APIs and Data Structures
Exported APIs include `pci_request_irq()`, `pci_free_irq()`, `pci_common_swizzle()`, `pci_check_and_mask_intx()`, and `pci_check_and_unmask_intx()`. Other important helpers are `pci_swizzle_interrupt_pin()`, `pci_get_interrupt_pin()`, `pci_assign_irq()`, and weak `pcibios_*` hooks.

## Control Flow
`pci_request_irq()` formats an IRQ name, chooses shared and optionally oneshot flags, resolves the Linux IRQ with `pci_irq_vector()`, and calls `request_threaded_irq()`. `pci_free_irq()` frees the vector and the allocated name. Swizzle helpers walk bridge hierarchy and rotate INTx pins by slot number, respecting ARI. `pci_assign_irq()` reads the interrupt pin, asks host-bridge swizzle/map callbacks for a platform IRQ, stores it in `dev->irq`, and writes `PCI_INTERRUPT_LINE`. INTx mask/unmask atomically reads command/status, checks interrupt pending state, and conditionally updates `PCI_COMMAND_INTX_DISABLE` under `pci_lock`.

## Dependencies
The file depends on generic IRQ APIs, PCI MSI/vector resolution through `pci_irq_vector()`, PCI host bridge `map_irq` and `swizzle_irq` callbacks, raw PCI bus ops, and global `pci_lock`.

## Integration Points
PCI drivers use `pci_request_irq()` and `pci_free_irq()` after allocating vectors. PCI enumeration/architecture code uses IRQ assignment helpers. Legacy INTx interrupt handlers can use check-and-mask helpers to implement shared interrupt mitigation.

## Risks
`dev_id` must be unique and non-NULL for shared IRQs. The INTx masking helper assumes a single dword read covers command and status, guarded by build-time layout checks. IRQ mapping depends on architecture-provided host bridge callbacks; absent callbacks leave runtime IRQ mapping unset.

## Test and Build Signals
Runtime signals include successful named IRQ allocation/free, correct INTx swizzling through nested bridges and ARI buses, correct `PCI_INTERRUPT_LINE` programming, and masking behavior that only disables INTx when the device actually has an interrupt pending.
