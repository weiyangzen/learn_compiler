# Research: sources/linux/drivers/net/usb/Makefile

## Purpose
This Makefile maps USB networking Kconfig symbols to built objects. It builds standalone USB network drivers and defines the ASIX AX8817X composite module layout.

## Important APIs/Data Structures
- `obj-$(CONFIG_USB_USBNET) += usbnet.o` builds the common usbnet framework.
- `obj-$(CONFIG_USB_NET_AX8817X) += asix.o` declares the ASIX module.
- `asix-y := asix_devices.o asix_common.o ax88172a.o` links three source files into `asix.o`.
- `obj-$(CONFIG_USB_NET_AQC111) += aqc111.o` builds the Aquantia/ASIX 5/2.5GbE USB driver.
- Other `obj-$(CONFIG_...)` lines connect CDC, WWAN, SMSC, Realtek, Pegasus, and other USB network drivers.

## Control Flow
Kbuild evaluates each `obj-$(CONFIG_SYMBOL)` line based on whether the symbol is `y`, `m`, or unset. For `USB_NET_AX8817X`, Kbuild creates a single linked object named `asix.o` from `asix_devices.o`, `asix_common.o`, and `ax88172a.o`, which is then built-in or modular according to the symbol. For `USB_NET_AQC111`, `aqc111.c` compiles as one module object.

## Dependencies
The Makefile depends on Kconfig symbols defined in the sibling `Kconfig` and elsewhere in the kernel tree. It also relies on source-level dependencies: `asix_devices.c` references `ax88172a_info` exported by `ax88172a.c`, and all ASIX objects share declarations from `asix.h`.

## Integration Points
This file is the build bridge between configuration and the source files in this work item. It ensures ASIX variants are shipped as one `asix` driver with a shared USB device table, while AQC111 remains a separate `aqc111` driver with its own USB device table and module registration.

## Risks
Removing or reordering composite members can create unresolved symbols, especially `ax88172a_info` and shared ASIX helpers. Adding a source file without extending `asix-y` would leave code unlinked. A mismatched Kconfig symbol would silently omit a driver from builds. Module naming is user-visible, so renaming object targets affects modprobe behavior.

## Test/Build Signals
Useful signals are successful `make M=drivers/net/usb` builds for modular configs and built-in allmod/all yes configs. `modinfo asix` should reflect the composite module and include USB aliases from `asix_devices.c`; `modinfo aqc111` should include aliases from `aqc111.c`. Linker errors for missing ASIX helper symbols indicate Makefile composition regressions.
