# Research: sources/linux/drivers/usb/gadget/udc/amd5536udc_pci.c

## Purpose

`amd5536udc_pci.c` is the PCI wrapper for the AMD5536 USB device controller. It handles PCI discovery, resource mapping, IRQ registration, DMA pool setup, and delegation to the shared UDC core.

## Important APIs and Data Structures

The file owns a singleton `struct udc *udc`, a PCI device ID table for AMD vendor ID and device `0x2096`, and `struct pci_driver udc_pci_driver`. It initializes fields in `struct udc` from `amd5536udc.h`, including register base pointers, FIFO pointers, physical address, IRQ, chip revision, PCI device, and device pointer.

## Control Flow

`udc_pci_probe()` enforces one controller instance, allocates `struct udc`, enables the PCI device, reserves and maps BAR0, validates/request IRQ, initializes register pointers, enables bus mastering/MWI, initializes DMA pools if requested, calls `udc_probe()`, and stores the singleton. Error paths unwind IRQ, ioremap, memory region, PCI enablement, DMA pools, and allocation. `udc_pci_remove()` unregisters the gadget UDC, checks no gadget driver remains bound, frees DMA pools, soft-resets hardware, releases IRQ/mapping/resource, disables PCI, and calls `udc_remove()`.

## Dependencies

It depends on PCI, interrupt, I/O mapping, DMA pool/module parameter infrastructure, and the shared AMD/Synopsys UDC core declarations from `amd5536udc.h`.

## Integration Points

Successful probe calls core `udc_probe()` to register with the gadget framework, while remove calls `usb_del_gadget_udc()` and core cleanup. The IRQ is handled by shared `udc_irq()`.

## Risks

The singleton prevents multiple devices. Remove uses the global `udc` for `usb_del_gadget_udc()` while also fetching `dev`, so singleton consistency matters. DMA alignment restrictions noted in comments affect gadget functions such as Ethernet. Failure unwinding must preserve PCI resource ownership.

## Test and Build Signals

Build with `CONFIG_USB_AMD5536UDC`, which selects `USB_SNP_CORE`. Hardware smoke tests should verify PCI bind, IRQ delivery, UDC registration, gadget enumeration, DMA and PIO modes, remove/unload after active gadget unbind, and error injection around IRQ and DMA pool setup.
