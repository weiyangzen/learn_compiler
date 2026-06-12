# Research: sources/linux/drivers/usb/Kconfig

## Purpose
This file is the top-level USB Kconfig menu. It defines global USB support options, host-side USB selection, PCI-related host support toggles, and sources the Kconfig files for USB core, host controllers, class drivers, storage, image, USB/IP, serial, miscellaneous, ATM, PHY, gadget, Type-C, and role-switch subsystems.

## Important APIs and Data Structures
The important entities are Kconfig symbols rather than C APIs. `USB_SUPPORT` gates the whole USB menu and depends on `HAS_IOMEM`. `USB` is the host-side USB tristate and selects `GENERIC_ALLOCATOR`, `USB_COMMON`, and `NLS`. `USB_PCI` gates PCI host-interface support. Endianness helper symbols such as `USB_OHCI_BIG_ENDIAN_DESC` and `USB_EHCI_BIG_ENDIAN_MMIO` are boolean configuration flags used by host-controller code.

## Control Flow
When `USB_SUPPORT` is enabled, the file sources common USB configuration and defines host support. If `USB` is enabled, it sources core, monitor, host, class, storage, image, and USB/IP menus. Dual-mode controller menus are sourced outside the `if USB` block but still under USB support. Port drivers and USB ATM are sourced only when host-side `USB` is enabled.

## Dependencies
The file depends on Kconfig include paths under `drivers/usb/*/Kconfig`, platform symbols such as `HAS_IOMEM`, `PCI`, `HAS_IOPORT`, architecture defaults, and subsystem symbols selected or referenced by nested menus.

## Integration Points
It is the root integration point by which `drivers/usb/atm/Kconfig` becomes visible and by which host-controller subtrees such as `drivers/usb/c67x00` are reached through their host Kconfig entries. Its symbols drive the top-level USB Makefile.

## Risks
Misplaced `source` statements or overly broad conditions can hide entire driver families. `USB_PCI` can be disabled on systems with non-PCI USB blocks, so code assuming PCI host support must depend on the right symbol. Menu nesting affects user-visible configurability.

## Test and Build Signals
Build signals are Kconfig resolution with `USB_SUPPORT=n`, `USB_SUPPORT=y USB=n`, and full host-side USB builds. Relevant checks include visibility of USB ATM only under host USB and consistency between configured symbols and subdirectory Makefile traversal.
