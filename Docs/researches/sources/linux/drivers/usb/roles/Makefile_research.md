# Research: sources/linux/drivers/usb/roles/Makefile

## Purpose
This Makefile connects USB role-switch Kconfig symbols to the objects built by kbuild.

## Important APIs/Data Structures
`obj-$(CONFIG_USB_ROLE_SWITCH) += roles.o` creates the role-switch class module or built-in object. `roles-y := class.o` defines its single implementation object. `obj-$(CONFIG_USB_ROLES_INTEL_XHCI) += intel-xhci-usb-role-switch.o` builds the Intel hardware driver.

## Control Flow
kbuild evaluates each `obj-$()` assignment from the selected configuration. The aggregate `roles.o` target is linked from `class.o`; the Intel file is compiled as its own module or built-in object.

## Dependencies
This file depends on symbols declared in the sibling `Kconfig`. It also assumes `class.c` and `intel-xhci-usb-role-switch.c` provide module metadata and driver registration.

## Integration Points
The Makefile is the build bridge between USB role-switch configuration and the compiled class/provider code. Other USB controller drivers link against exported symbols from `roles.o` only when `USB_ROLE_SWITCH` is enabled.

## Risks
Adding new role providers requires adding both Kconfig symbols and matching `obj-$()` entries. If `roles-y` grows, ordering could matter for init sections or symbol references.

## Test/Build Signals
Build signals are the presence of `roles.o`/`roles.ko` when `CONFIG_USB_ROLE_SWITCH` is set and `intel-xhci-usb-role-switch.o`/`.ko` when `CONFIG_USB_ROLES_INTEL_XHCI` is set.
