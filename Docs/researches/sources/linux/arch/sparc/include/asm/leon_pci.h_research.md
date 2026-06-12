# Research: sources/linux/arch/sparc/include/asm/leon_pci.h

## Purpose
Defines the small LEON PCI host-controller descriptor used to hand PCI resource and IRQ mapping policy into LEON PCI initialization.

## Important APIs/Data Structures
- `struct leon_pci_info` bundles `pci_ops`, I/O and memory resources, bus-number resource, and a `map_irq` callback.
- Exports `leon_pci_init(struct platform_device *ofdev, struct leon_pci_info *info)`.

## Control Flow
Platform code fills a `leon_pci_info` instance with controller-specific callbacks/resources and passes it to `leon_pci_init()`, which then registers the LEON PCI host bridge.

## Dependencies
- Depends on PCI core types and platform-device setup, though the header itself forward relies on those surrounding includes in consumers.

## Integration Points
LEON PCI host drivers and board support code use this as the contract between device-tree discovery and generic PCI registration.

## Risks
Resource window or IRQ callback mistakes would break PCI enumeration or device interrupt routing. The struct is compact, so missing initialization is easy to overlook.

## Test/Build Signals
Build signal is successful LEON PCI host-controller compilation. Runtime signals are correct PCI bus discovery and working device interrupts.
