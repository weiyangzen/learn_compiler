# Research: sources/linux/drivers/pci/devres.c

## Purpose
This file implements managed-resource helpers for PCI drivers. It wraps PCI enablement, MWI, INTx state, config-space remapping, I/O-space remapping, BAR requests, BAR mappings, ranged mappings, and legacy `pcim_iomap_table()` compatibility in devres cleanup actions.

## Important APIs/data structures
- `struct pcim_addr_devres` records managed BAR regions and mappings with type, BAR number, base address, offset, and length.
- `struct pcim_iomap_devres` is the deprecated legacy whole-BAR mapping table.
- `devm_pci_remap_iospace()`, `devm_pci_remap_cfgspace()`, and `devm_pci_remap_cfg_resource()` provide managed remapping for PCI I/O/config resources.
- `pcim_enable_device()`, `pcim_pin_device()`, `pcim_set_mwi()`, and `pcim_intx()` manage common PCI device state.
- `pcim_iomap*()` and `pcim_request*()` helpers manage BAR mappings and reservations.

## Control flow
Most public helpers allocate a devres record, perform the PCI operation, and register a cleanup callback that reverses it on driver detach. Mapping helpers either map a whole BAR or a BAR range, then add the mapping to devres; legacy whole-BAR helpers also update `pcim_iomap_table()`. Manual unmap or release APIs construct a search key and call `devres_release()` to invoke the normal cleanup path early.

## Dependencies
- Depends on the PCI core for `pci_enable_device()`, `pci_request_region()`, `pci_iomap()`, `pci_iounmap()`, `pci_intx()`, and related helpers.
- Uses generic devres allocation, matching, and release APIs.
- Includes internal `pci.h` for PCI core helper declarations.

## Integration points
- PCI drivers use these helpers to reduce error-path and remove-path cleanup.
- The VMD driver in this work item uses `pcim_enable_device()` and `pcim_iomap()`.
- The deprecated table remains for older drivers that call `pcim_iomap_table()` after whole-BAR mappings.
- Managed config remapping is used by host-controller drivers that need PCI-specific memory attributes.

## Risks
- Some APIs return `NULL` for historical compatibility while newer APIs return `IOMEM_ERR_PTR()`, so caller error handling must match each function.
- The legacy table tracks only whole-BAR mappings and can diverge if a caller mixes old and new APIs incorrectly.
- `pcim_intx()` preserves only the original INTx state from the first call; later state changes are intentionally not restored.
- `pcim_pin_device()` prevents managed disablement, so drivers must use it only when the device really must remain enabled.

## Test/build signals
- Build coverage comes from PCI core plus drivers using managed helpers.
- Unit-style coverage should exercise success and failure paths for request/map/release, invalid BARs, ranged maps, and legacy table updates.
- Runtime validation includes driver bind/unbind cycles with resource leak checks and correct restoration of INTx, MWI, and device enable state.
