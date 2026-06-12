# Research: sources/linux/drivers/usb/gadget/udc/bdc/Kconfig

## Purpose
This Kconfig entry exposes the Broadcom BDC USB3.0 device controller UDC driver to kernel configuration. It controls whether the BDC gadget controller is omitted, built in, or built as a module.

## Important APIs and Data Structures
The key symbol is `USB_BDC_UDC`, declared as a tristate option named "Broadcom USB3.0 device controller IP driver(BDC)". It depends on `USB_GADGET` and `HAS_DMA`, and defaults to enabled on `ARCH_BRCMSTB`.

## Control Flow
Kconfig selection sets `CONFIG_USB_BDC_UDC`, which the local Makefile uses to build `bdc.o`. The help text tells users to select the driver when the SoC contains Broadcom BDC IP and documents that module builds produce `bdc`.

## Dependencies
The entry requires the generic USB gadget subsystem and DMA support. It is biased toward Broadcom STB platforms through `default ARCH_BRCMSTB`, but the dependency itself is not limited to that architecture.

## Integration Points
This symbol gates compilation of the BDC sources in `drivers/usb/gadget/udc/bdc/Makefile`. It also affects platform-driver availability for device tree compatibles handled by `bdc_core.c`.

## Risks
Because the default is architecture-driven, unsupported boards may still need explicit device tree and platform resources before the driver can bind successfully. Disabling `USB_GADGET` or DMA support makes the option unavailable.

## Test and Build Signals
Configuration output should show `CONFIG_USB_BDC_UDC=y` or `m` when selected. A module build should create a `bdc` module from the BDC object list.
