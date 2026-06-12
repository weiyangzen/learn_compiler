# Research: sources/linux/drivers/usb/Makefile

## Purpose
This file is the top-level build router for USB drivers. It maps Kconfig symbols to USB subdirectories so selected core, host-controller, gadget, class, storage, ATM, Type-C, role, and auxiliary drivers are included in the kernel build.

## Important APIs and Data Structures
The key build constructs are `obj-$(CONFIG_...) += directory/` assignments. `CONFIG_USB_COMMON`, `CONFIG_USB`, and `CONFIG_USB_SUPPORT` route common, core, and PHY code. `CONFIG_USB_C67X00_HCD` routes the Cypress C67x00 host-controller directory. `CONFIG_USB_ATM` and `CONFIG_USB_SPEEDTOUCH` route the ATM directory.

## Control Flow
Kbuild evaluates each `obj-*` line after Kconfig selection. Multiple symbols can route the same subdirectory, such as `host/`, `storage/`, `class/`, and `atm/`; the subdirectory Makefile then decides which objects to build. The file does not compile code directly, but determines which child Makefiles participate.

## Dependencies
The file depends on symbol definitions from `drivers/usb/Kconfig` and nested Kconfig files. It relies on child Makefiles existing for every routed directory.

## Integration Points
This file connects top-level USB configuration to this work item's ATM and C67x00 code: `obj-$(CONFIG_USB_ATM) += atm/`, `obj-$(CONFIG_USB_SPEEDTOUCH) += atm/`, and `obj-$(CONFIG_USB_C67X00_HCD) += c67x00/`. It also keeps common USB code reachable when `CONFIG_USB_SUPPORT` is enabled.

## Risks
The same directory can be entered due to more than one symbol; child Makefiles must be robust to that. If a subdirectory is not routed under every symbol that can build its objects, selected drivers may silently not compile. Broad routes such as `obj-$(CONFIG_USB) += misc/` can include many optional object decisions downstream.

## Test and Build Signals
Build validation is mostly configuration-matrix based: enabling `USB_C67X00_HCD` should descend into `c67x00/`; enabling `USB_ATM` or `USB_SPEEDTOUCH` should descend into `atm/`; disabling USB support should avoid unrelated USB subtrees.
