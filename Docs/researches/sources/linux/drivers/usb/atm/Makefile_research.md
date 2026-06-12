# Research: sources/linux/drivers/usb/atm/Makefile

## Purpose
This Makefile builds the USB ATM/xDSL driver objects selected by `drivers/usb/atm/Kconfig`. It separates the common `usbatm` core from specific USB DSL modem mini-drivers.

## Important APIs and Data Structures
The build entries are `cxacru.o`, `speedtch.o`, `ueagle-atm.o`, `usbatm.o`, and `xusbatm.o`. Each is controlled by the matching Kconfig symbol: `CONFIG_USB_CXACRU`, `CONFIG_USB_SPEEDTOUCH`, `CONFIG_USB_UEAGLEATM`, `CONFIG_USB_ATM`, and `CONFIG_USB_XUSBATM`.

## Control Flow
Kbuild includes `usbatm.o` whenever `CONFIG_USB_ATM` is enabled. Hardware mini-driver objects are added only when their individual symbols are enabled. Because mini-drivers call exported `usbatm_usb_probe()` and `usbatm_usb_disconnect()`, builds must include the common core whenever those drivers are enabled through the Kconfig menu.

## Dependencies
The file depends on the symbols from the ATM Kconfig file and on the source files in the same directory. Link-time dependencies include exported symbols from `usbatm.o` for the mini-drivers.

## Integration Points
This Makefile is reached from the top-level USB Makefile via `obj-$(CONFIG_USB_ATM)` and `obj-$(CONFIG_USB_SPEEDTOUCH)`. It connects the Kconfig options to the actual modules documented by the help text: `usbatm`, `speedtch`, `cxacru`, `ueagle-atm`, and `xusbatm`.

## Risks
If a mini-driver could be selected without `CONFIG_USB_ATM`, unresolved references to the shared core would result. The top-level Makefile separately routes `atm/` for `CONFIG_USB_SPEEDTOUCH`, so directory traversal assumptions must remain consistent with this child Makefile.

## Test and Build Signals
Build checks should cover built-in and module combinations for `USB_ATM` with each mini-driver. A successful module build should produce the expected object/module and resolve `usbatm` exports for mini-driver probe/disconnect paths.
