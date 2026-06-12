# Research: sources/linux/drivers/usb/usbip/Makefile

## Purpose
This Makefile maps USB/IP Kconfig selections to kernel objects and module composition. It also wires USB/IP debug builds to the `DEBUG` preprocessor definition.

## Important APIs and Data Structures
The key build variables are `ccflags-$(CONFIG_USBIP_DEBUG)`, `obj-$(CONFIG_USBIP_CORE)`, `usbip-core-y`, `obj-$(CONFIG_USBIP_VHCI_HCD)`, `vhci-hcd-y`, `obj-$(CONFIG_USBIP_HOST)`, `usbip-host-y`, `obj-$(CONFIG_USBIP_VUDC)`, and `usbip-vudc-y`.

## Control Flow
There is no runtime flow. During kernel build, Kbuild uses the selected config symbols to decide which composite objects to build and which source files are linked into each module or built-in object.

## Dependencies
Dependencies are supplied by Kconfig and by included source headers. This file assumes the core sources `usbip_common.o` and `usbip_event.o`, VHCI sources `vhci_sysfs.o`, `vhci_tx.o`, `vhci_rx.o`, and `vhci_hcd.o`, host sources `stub_dev.o`, `stub_main.o`, `stub_rx.o`, and `stub_tx.o`, and VUDC sources including files beyond this work item.

## Integration Points
`usbip-core` provides symbols consumed by host, VHCI, and VUDC modules. `vhci-hcd` provides the client-side virtual host controller. `usbip-host` provides server-side physical USB device export. `usbip-vudc` provides the virtual gadget-device controller.

## Risks
The composite objects must stay synchronized with declarations in local headers. Missing one source can cause unresolved symbols, especially for VUDC where this Makefile links `vudc_sysfs.o`, `vudc_tx.o`, `vudc_rx.o`, `vudc_transfer.o`, and `vudc_main.o` in addition to `vudc_dev.o`.

## Test and Build Signals
Build signals include successful object composition for each selected module and `-DDEBUG` appearing only when `CONFIG_USBIP_DEBUG=y`. Link failures would point directly at mismatches between header prototypes and the `*-y` object lists.
