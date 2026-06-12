# Research: sources/linux/drivers/usb/gadget/udc/cdns2/cdns2-pci.c

## Purpose
`cdns2-pci.c` is the PCI glue driver for the Cadence USBHS-DEV gadget controller. It discovers the PCI function, maps BAR resources, initializes the CDNS2 private device object with PCI-specific capabilities, hands control to the shared CDNS2 gadget layer, and wires system sleep callbacks to the gadget suspend/resume helpers.

## Important APIs and Data Structures
The main entry points are `cdns2_pci_probe()`, `cdns2_pci_remove()`, `cdns2_pci_suspend()`, and `cdns2_pci_resume()`. The PCI device table matches `PCI_VENDOR_ID_CDNS` and `PCI_DEVICE_ID_CDNS_USB` with class `PCI_CLASS_SERIAL_USB_DEVICE`. The `pci_driver` named `cdns2-pci` registers through `module_pci_driver()`.

The driver allocates `struct cdns2_device`, defined in `cdns2-gadget.h`, and fills `regs`, `irq`, `dev`, `eps_supported`, `onchip_tx_buf`, and `onchip_rx_buf`. It uses `PCI_BAR_DEV` for the device register BAR and requires `pdev->devfn == PCI_DEV_FN_DEVICE`.

## Control Flow
Probe first validates that the ID exists, the PCI function number is zero, and the class is USB device. It enables the device with `pcim_enable_device()`, sets bus mastering, allocates `struct cdns2_device` with devres, requests and maps BAR 0, stores the IRQ, sets conservative endpoint and on-chip buffer capabilities, and calls `cdns2_gadget_init()`. On success it stores private data with `pci_set_drvdata()`, enables wakeup, and lets runtime PM drop the usage count for run-wake-capable devices.

Remove reverses the glue-level runtime PM adjustment and calls `cdns2_gadget_remove()`. System suspend and resume simply fetch `struct cdns2_device` from driver data and call `cdns2_gadget_suspend()` or `cdns2_gadget_resume(priv_dev, 1)`.

## Dependencies
The file depends on PCI core helpers, runtime PM, managed allocation, managed MMIO mapping, and the CDNS2 gadget implementation declared by `cdns2-gadget.h`. It uses Cadence PCI IDs from the kernel PCI ID namespace and requires the generic gadget layer indirectly through `cdns2_gadget_init()`.

## Integration Points
The PCI boundary is BAR 0, the device IRQ, PCI class matching, wakeup capability, and runtime PM. The internal CDNS2 boundary is the `struct cdns2_device` contract consumed by `cdns2_gadget_init()` and later suspend/resume/remove helpers. The endpoint-capability handoff is `eps_supported = 0x000f000f`, with `onchip_tx_buf` and `onchip_rx_buf` both set to 16 KB.

## Risks
The class/devfn validation is strict; valid hardware exposed with a different function number or class would not probe. BAR request and ioremap failures return early before shared gadget init. The endpoint capability bitmap is hard-coded and must match the PCI IP instance. Runtime PM only uses `pm_runtime_put_noidle()`/`pm_runtime_get_noresume()` for `pci_dev_run_wake()` devices, so incorrect wake capability reporting may leave usage accounting wrong. Resume passes `hibernated = 1`, which assumes the shared gadget resume path handles PCI system sleep as a hibernated-style restore.

## Test and Build Signals
Build signals are successful compilation with PCI and CDNS2 gadget support enabled, plus a populated `MODULE_DEVICE_TABLE(pci, cdns2_pci_ids)`. Runtime signals include probe logs, BAR mapping success, gadget UDC registration through `cdns2_gadget_init()`, visible PCI modalias `pci:cdns2`, working system suspend/resume, and clean remove with no leaked gadget device or runtime PM imbalance.
