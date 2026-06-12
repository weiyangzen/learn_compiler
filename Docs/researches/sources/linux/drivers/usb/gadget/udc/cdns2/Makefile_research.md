# Research: sources/linux/drivers/usb/gadget/udc/cdns2/Makefile

## Purpose
This Makefile defines the object composition for the Cadence USBHS Device Controller PCI UDC driver and its optional trace support.

## Important APIs and Data Structures
`obj-$(CONFIG_USB_CDNS2_UDC) += cdns2-udc-pci.o` declares the composite module. When the UDC symbol is enabled, `cdns2-pci.o`, `cdns2-gadget.o`, and `cdns2-ep0.o` are linked into it. When `CONFIG_TRACING` is enabled, `cdns2-trace.o` is also included. `CFLAGS_cdns2-trace.o := -I$(src)` ensures trace generation can find local headers.

## Control Flow
The kernel build system expands the composite object based on Kconfig symbols. Trace support is conditional and additive.

## Dependencies
The build depends on `CONFIG_USB_CDNS2_UDC` and optionally `CONFIG_TRACING`. The listed source files depend on local headers such as `cdns2-gadget.h`, `cdns2-trace.h`, and debug helpers.

## Integration Points
This file links the PCI binding layer with gadget transfer logic and EP0 control handling. It also integrates kernel tracing definitions when tracing is configured.

## Risks
Trace include path handling must remain correct because generated trace headers often depend on include order. New source files must be added to the composite target or they will not be linked into the module.

## Test and Build Signals
With `CONFIG_USB_CDNS2_UDC=m`, the expected module is `cdns2-udc-pci.ko`. With `CONFIG_TRACING=y`, trace symbols from `cdns2-trace.o` should resolve.
