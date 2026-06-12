# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/aq_pci_func.h

## Purpose
`aq_pci_func.h` declares the small PCI-facing API shared between PCI glue and the NIC layer: board revision metadata, IRQ allocation/free helpers, IRQ type discovery, and driver register/unregister entry points.

## Important APIs/Data Structures
- `struct aq_board_revision_s` maps a PCI device ID and hardware revision to concrete `aq_hw_ops` and `aq_hw_caps_s`.
- `aq_pci_func_alloc_irq()` and `aq_pci_func_free_irqs()` wrap Linux IRQ allocation/freeing for NIC vectors, link IRQs, and PTP IRQs.
- `aq_pci_func_get_irq_type()` reports whether the device is using MSI-X, MSI, or INTx.
- `aq_pci_func_register_driver()` and `aq_pci_func_unregister_driver()` expose PCI driver registration to module init/exit code.

## Control Flow
The header has declarations only. At runtime, `aq_nic_cfg_start()` queries `aq_pci_func_get_irq_type()` during configuration, and `aq_nic_start()/stop()` use IRQ allocation/freeing through this interface. Module-level code outside this subset calls register/unregister to attach the PCI driver.

## Dependencies
It includes `aq_common.h` and `aq_nic.h`, and relies on Linux PCI/IRQ types indirectly through those headers and included kernel declarations.

## Integration Points
The board revision structure connects PCI ID probing with A0/B0 hardware ops tables. IRQ helpers integrate `aq_nic.c`, `aq_vec.c`, and `aq_ptp.c` with PCI vector allocation state tracked in `aq_nic_s`.

## Risks
- Consumers must pass the correct IRQ argument object: vector IRQs use `aq_vec_s`, link IRQ uses `aq_nic_s`, and PTP IRQ uses `aq_ptp_s`.
- `msix_entry_mask` handling in the implementation assumes vector indices fit in a 32-bit mask.

## Test/Build Signals
Compile validation checks that Linux IRQ handler types and local `aq_nic_s` declarations are visible. Runtime validation comes from probe/start/stop paths allocating and freeing MSI-X/MSI/INTx IRQs without leaks or wrong private data.
