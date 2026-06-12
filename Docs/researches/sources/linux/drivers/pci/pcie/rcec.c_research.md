# Research: sources/linux/drivers/pci/pcie/rcec.c

## Purpose

This file implements PCIe Root Complex Event Collector support. It discovers the RCEC extended capability, records the RCiEP association information in `struct pci_dev`, links associated Root Complex Integrated Endpoints back to their collector, and offers a walker for other PCIe services that need to visit all RCiEPs handled by an RCEC.

## Important APIs and Data Structures

- `struct rcec_ea`, stored as `dev->rcec_ea`, holds the RCiEP bitmap and optional bus number range read from the RCEC extended capability.
- `struct walk_rcec_data` carries the RCEC device, caller callback, and caller data through `pci_walk_bus()`.
- `pci_rcec_init()` allocates and fills RCEC association data for devices of type `PCI_EXP_TYPE_RC_EC`.
- `pci_rcec_exit()` frees the association state.
- `pcie_link_rcec()` assigns `dev->rcec` on associated RCiEP devices.
- `pcie_walk_rcec()` invokes a caller callback for each associated RCiEP.

## Control Flow

Initialization first rejects non-RCEC devices, then looks up `PCI_EXT_CAP_ID_RCEC`. If present, it allocates `struct rcec_ea`, reads `PCI_RCEC_RCIEP_BITMAP`, and conditionally reads `PCI_RCEC_BUSN` when the capability version supports it. Older versions use the sentinel `nextbusn = 0xff`, `lastbusn = 0x00` to mean same-bus associations only.

Association checks are centralized in `rcec_assoc_rciep()`: RCiEPs on buses in the advertised range are accepted, while same-bus RCiEPs must match a device-number bit in the bitmap. `walk_rcec()` first scans the RCEC's own bus, then scans each bus in the optional range with `pci_find_bus()` and `pci_walk_bus()`. `pcie_link_rcec()` uses that traversal to store the collector pointer on each RCiEP; `pcie_walk_rcec()` uses it to run caller-provided work.

## Dependencies

The implementation depends on PCI core config-space helpers, PCIe type decoding, `pci_find_ext_capability()`, `pci_read_config_dword()`, `pci_walk_bus()`, `pci_find_bus()`, and bitmap iteration. It includes `../pci.h` for internal PCI declarations and uses PCI register definitions from `<linux/pci_regs.h>`.

## Integration Points

`pci_rcec_init()` is called during PCI capability initialization in probe code, and `pci_rcec_exit()` is part of PCI device capability teardown. AER, PME, or other PCIe error/reporting paths can use `pcie_walk_rcec()` to propagate collector handling to RCiEPs. `dev->rcec` becomes the integration link between an endpoint and its event collector.

## Risks

The callback return value documented by `pcie_walk_rcec()` is not actually propagated by `walk_rcec_helper()` or `walk_rcec()`, so traversal does not stop early when the user callback returns nonzero. The same-bus bitmap only covers 32 device numbers, which matches PCI slot numbering but makes correctness dependent on `PCI_SLOT(devfn)` mapping. Missing or malformed RCEC BUSN information silently narrows traversal to same-bus devices.

## Test and Build Signals

Build coverage requires PCIe support and the internal PCI core objects that call `pci_rcec_init()`. Useful runtime signals are `pci_dbg()` messages saying PME and error events are signaled via the collector, and correct population of `dev->rcec` for RCiEPs. Focused tests would need hardware or emulation with an RCEC extended capability, same-bus bitmap associations, and bus-range associations.
