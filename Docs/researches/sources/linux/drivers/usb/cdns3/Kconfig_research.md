# Research: sources/linux/drivers/usb/cdns3/Kconfig

## Purpose
This Kconfig file declares build-time configuration for Cadence USBSS, USBSSP, CDNS3, CDNSP, host, gadget, PCI, and SoC glue support.

## Important APIs and Data Structures
The key symbols are `USB_CDNS_SUPPORT`, `USB_CDNS3`, `USB_CDNS3_GADGET`, `USB_CDNS3_HOST`, `USB_CDNS3_PCI_WRAP`, `USB_CDNS3_TI`, `USB_CDNS3_IMX`, `USB_CDNS3_STARFIVE`, `USB_CDNSP_PCI`, `USB_CDNSP_GADGET`, and `USB_CDNSP_HOST`. `USB_CDNS_HOST` is an internal bool selected by host-capable variants.

## Control Flow
The file first exposes common Cadence support when USB support, host or gadget support, and DMA are available. Under that common support it enables the CDNS3 dual-role controller, then conditionally exposes gadget and host roles plus PCI/TI/i.MX/StarFive wrappers. It separately exposes CDNSP PCI support and role toggles for the newer XHCI-like peripheral controller.

## Dependencies
The configuration depends on kernel USB core options, USB gadget support, PCI and ACPI for PCI wrappers, architecture symbols such as `ARCH_K3`, `ARCH_MXC`, and `ARCH_STARFIVE`, `HAS_DMA`, and `COMPILE_TEST` for cross-build coverage.

## Integration Points
The selected symbols directly drive `drivers/usb/cdns3/Makefile`, which decides whether to build common DRD code, host integration, gadget code, trace support, and platform glue modules. Host selections pull in the standard XHCI platform path via `USB_XHCI_PLATFORM` when the XHCI HCD is enabled.

## Risks
The role symbols use bool dependencies that must align with whether USB core or gadget support is built-in or modular. Incorrect dependencies can produce impossible link combinations, missing host/gadget role code, or glue drivers built without the core CDNS3 module they instantiate.

## Test and Build Signals
Build signals include `cdns3.ko`, `cdns3-pci.ko`, `cdns3-ti.ko`, `cdns3-imx.ko`, `cdns3-starfive.ko`, and `cdnsp.ko` appearing for the expected symbol combinations. Config testing should cover host-only, gadget-only, dual-role, built-in USB core, modular USB core, and `COMPILE_TEST` platform glue builds.
