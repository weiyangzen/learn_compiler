# Research: sources/linux/drivers/usb/cdns3/cdns3-pci-wrap.c

## Purpose
This file wraps Cadence USBSS PCI functions into a synthetic `cdns-usb3` platform device so the generic CDNS3 platform driver can consume named host, peripheral, and OTG resources.

## Important APIs and Data Structures
`struct cdns3_wrap` stores the registered platform device, six resources, and the PCI function number that created the platform child. Resource indexes represent host IRQ, peripheral IRQ, OTG IRQ, xHCI memory, device memory, and DRD memory. Constants map PCI BARs and expected PCI function numbers: function 0 supplies host/device resources and function 1 supplies OTG resources.

## Control Flow
Probe validates the function number, locates the sibling PCI function with the same vendor/device, enables the current PCI device, and fills the shared resource array from the relevant BARs and IRQ. When the sibling function is already enabled, probe has both halves of the resource set and registers a `cdns-usb3` platform device with those resources and DMA mask. Remove unregisters the platform device from the function that created it and frees wrapper state after the sibling is no longer enabled.

## Dependencies
The wrapper depends on PCI core APIs, platform-device registration, Cadence PCI IDs, DMA mask propagation, and the generic CDNS3 platform driver's expected resource names: `host`, `peripheral`, `otg`, `xhci`, `dev`, and `otg`.

## Integration Points
The registered platform device binds to `cdns3-plat.c`, reusing the same core/resource path as devicetree platforms. Function 0 contributes xHCI and device resources; function 1 contributes DRD/OTG resources, so both PCI functions must participate before the platform child is complete.

## Risks
The two-function discovery and lifetime model is delicate: resources are accumulated across probes, and platform registration only happens when the second function arrives. Incorrect probe/remove ordering can leave incomplete resources or stale wrapper state. The host and peripheral IRQs intentionally share the same PCI IRQ for function 0, so interrupt sharing must remain supported by downstream handlers.

## Test and Build Signals
Build coverage requires `USB_CDNS3_PCI_WRAP`, `USB_PCI`, and ACPI. Runtime signals include both PCI functions probing, one `cdns-usb3` platform child registering with six named resources, successful generic CDNS3 probe afterward, and clean unregister/free behavior regardless of which PCI function is removed first.
