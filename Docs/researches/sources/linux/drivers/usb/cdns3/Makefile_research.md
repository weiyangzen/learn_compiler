# Research: sources/linux/drivers/usb/cdns3/Makefile

## Purpose
This Makefile maps Cadence USB Kconfig selections to object files and module composition for CDNS3, CDNSP, common DRD code, platform wrappers, and tracing objects.

## Important APIs and Data Structures
The main composite objects are `cdns-usb-common-y`, `cdns3-y`, and `cdnsp-udc-pci-y`. `cdns-usb-common-y` starts with `core.o drd.o` and conditionally adds `host.o`. `cdns3-y` starts with `cdns3-plat.o` and conditionally adds `cdns3-gadget.o cdns3-ep0.o` plus `cdns3-trace.o` when tracing is enabled. CDNSP conditionally adds ring, gadget, memory, EP0, and trace objects.

## Control Flow
The Makefile first adds include paths for trace object compilation. It then chooses whether common CDNS objects are always module objects when `CONFIG_USB=m` or controlled by their own Kconfig symbols otherwise. Platform wrapper objects are built independently from their glue symbols, while gadget and host pieces are included in composite objects only when role symbols are enabled.

## Dependencies
It depends on Kbuild composite-object syntax, Kconfig symbols from `Kconfig`, and trace header include-path requirements for `define_trace.h`.

## Integration Points
This file is the concrete build integration for the CDNS3 platform driver, PCI wrapper, TI/i.MX/StarFive wrappers, common DRD core, XHCI host role, and gadget role implementation. The `CFLAGS_*trace.o := -I$(src)` lines ensure generated tracepoint code can include local trace headers correctly.

## Risks
Module-vs-built-in combinations are subtle when `CONFIG_USB=m`; the Makefile forces common objects into modules in that case to keep symbols available. Missing a conditional object can compile a wrapper but leave a role unregistered. Trace objects must only be added when gadget code exists and tracing is configured, otherwise tracepoint definitions can be missing or duplicated.

## Test and Build Signals
Useful build signals are successful `allyesconfig`, `allmodconfig`, and role-specific builds for CDNS3 and CDNSP. Object inspection should show `cdns3-ep0.o` and `cdns3-gadget.o` only with `USB_CDNS3_GADGET`, `host.o` only with `USB_CDNS_HOST`, and trace objects only with both gadget support and `CONFIG_TRACING`.
