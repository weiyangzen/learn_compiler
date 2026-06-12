# Research: sources/linux/drivers/pci/controller/pci-hyperv-intf.c

## Purpose
This file provides a small exported interface layer for other drivers to communicate with the Hyper-V PCI frontend's configuration block operations. It lets consumers read, write, and register invalidation callbacks without depending directly on the frontend implementation.

## Important APIs and Data Structures
The global `struct hyperv_pci_block_ops hvpci_block_ops` is exported. Exported wrapper functions are `hyperv_read_cfg_blk()`, `hyperv_write_cfg_blk()`, and `hyperv_reg_block_invalidate()`. The callbacks operate on `struct pci_dev`, caller buffers, block IDs, returned byte counts, and invalidation masks.

## Control Flow
Each wrapper checks whether the corresponding function pointer in `hvpci_block_ops` is installed. If not, it returns `-EOPNOTSUPP`. If present, it forwards the arguments to the Hyper-V PCI frontend callback and returns the frontend result.

## Dependencies
The file depends on Hyper-V PCI definitions from `<linux/hyperv.h>`, PCI device types, module/export infrastructure, and the frontend driver that populates `hvpci_block_ops`.

## Integration Points
Other kernel drivers can call these exported symbols to access Hyper-V PCI config blocks. The Hyper-V PCI frontend integrates by assigning the function pointers in the exported `hvpci_block_ops` structure.

## Risks
The global ops structure has no local locking in this file, so safe publication and lifetime must be handled by the Hyper-V frontend. Callers must handle `-EOPNOTSUPP` when the frontend is absent or a given operation is unsupported. Buffer length and block ID validation are delegated to the callback implementation.

## Test and Build Signals
Build signals include exported symbols resolving for Hyper-V PCI consumers. Runtime signals include wrappers returning `-EOPNOTSUPP` before ops registration and forwarding successful reads, writes, and invalidation registrations once the frontend supplies callbacks.
