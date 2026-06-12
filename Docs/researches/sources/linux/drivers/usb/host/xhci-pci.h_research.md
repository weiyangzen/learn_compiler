# Research: sources/linux/drivers/usb/host/xhci-pci.h

## Purpose

`xhci-pci.h` exposes the common PCI xHCI probe/remove entry points so specialized PCI wrappers can reuse generic PCI HCD setup.

## Important APIs/Data Structures

- `xhci_pci_common_probe(struct pci_dev *dev, const struct pci_device_id *id)` performs generic PCI xHCI setup after any wrapper-specific preparation.
- `xhci_pci_remove(struct pci_dev *dev)` performs shared PCI removal.
- The file relies on `struct pci_dev` and `struct pci_device_id` from PCI headers included by users.

## Control Flow

The header has no runtime control flow. It establishes the compile-time contract used by `xhci-pci-renesas.c` to run firmware preparation before invoking the common probe and to share the remove path.

## Dependencies

It depends on PCI type definitions from the including translation unit. The implementations live in `xhci-pci.c` and are exported in namespace `xhci`.

## Integration Points

Renesas PCI glue includes this header and calls both functions. The split keeps firmware-loading logic out of the generic PCI driver while avoiding duplicate HCD creation, interrupt, PM, and quirk code.

## Risks

Callers must ensure any device-specific initialization is complete before `xhci_pci_common_probe()`. Because the header does not include PCI headers itself, include ordering in users must provide the PCI types.

## Test/Build Signals

Compilation of `xhci-pci-renesas.c` with `xhci-pci.c` validates the declarations and namespace exports. Runtime success is visible when specialized wrappers bind devices and still get normal PCI xHCI behavior.
