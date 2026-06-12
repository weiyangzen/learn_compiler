# Research: sources/linux/drivers/usb/host/ohci-pci.c

## Purpose
`ohci-pci.c` is PCI bus glue for generic PCI OHCI controllers. It registers the PCI driver, applies chipset-specific quirks before shared OHCI setup, and wires PCI PM callbacks to the common OHCI suspend/resume logic.

## Important APIs/data structures
- `ohci_pci_quirks[]` maps PCI IDs to quirk functions.
- Quirk flags include AMD756, SuperIO, ZFMicro, Toshiba big-endian MMIO, NEC restart, AMD PLL/prefetch/global suspend, Loongson register offset, and QEMU timing.
- `ohci_pci_reset()` applies matched quirks and then calls `ohci_setup()`.
- `pci_ids[]` matches class `PCI_CLASS_SERIAL_USB_OHCI` and one STMicro device.

## Control flow
Module init clones the generic OHCI HCD driver with `pci_overrides`, installs PCI PM callbacks when enabled, and registers `ohci_pci_driver`. PCI probe delegates to `usb_hcd_pci_probe()`. Reset matches quirk IDs, runs the quirk function, then performs generic OHCI setup and propagates PCI wake capability to `OHCI_CTRL_RWC`. PCI remove and shutdown use USB HCD PCI helpers.

## Dependencies
Depends on PCI core, USB HCD PCI glue, shared OHCI core, and `pci-quirks.h` helper functions for AMD PLL/prefetch behavior.

## Integration points
Quirk flags set here are consumed by `ohci.h`, `ohci-hcd.c`, `ohci-hub.c`, and `ohci-q.c`. NEC quirk initializes `ohci->nec_work`, which `ohci_irq()` schedules on unrecoverable errors. PCI PM hooks call exported `ohci_suspend()` and `ohci_resume()`.

## Risks
Quirk matching is broad for some vendors and can alter controller behavior significantly. The Loongson quirk mutates `hcd->regs` by adding 4 KiB, so resource assumptions differ from the BAR. Big-endian Toshiba support fails unless the kernel is configured for big-endian MMIO. Broken suspend quirks disable root-hub wakeup to avoid bad hardware behavior.

## Test/build signals
Build with `CONFIG_USB_PCI`, PCI PM, and endian options for relevant targets. Runtime signals include successful probe through `usb_hcd_pci_probe()`, correct quirk logging, stable suspend/resume on quirked chipsets, NEC restart work on simulated UE, and normal enumeration on generic PCI OHCI devices.
