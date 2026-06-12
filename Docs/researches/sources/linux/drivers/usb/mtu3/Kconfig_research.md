# Research: sources/linux/drivers/usb/mtu3/Kconfig

## Purpose
This file defines configuration for the MediaTek USB3 Dual Role controller driver. It lets builds select host-only, gadget-only, or dual-role MTU3 operation.

## Important APIs and Data Structures
`USB_MTU3` is the top-level tristate. The mode choice contains `USB_MTU3_HOST`, `USB_MTU3_GADGET`, and `USB_MTU3_DUAL_ROLE`. `USB_MTU3_DEBUG` enables debug messages through Makefile `ccflags`.

## Control Flow
Selecting `USB_MTU3` enables the mode choice. Defaults prefer dual-role when both USB host and gadget frameworks are available, host-only when only host is available, and gadget-only when only gadget is available.

## Dependencies
The driver depends on USB or USB_GADGET, MediaTek architecture or compile testing, and EXTCON availability handling. Host mode can select `USB_XHCI_MTK`; dual-role selects `USB_ROLE_SWITCH` and depends on EXTCON compatibility.

## Integration Points
The selected symbols control object inclusion in `drivers/usb/mtu3/Makefile`, deciding whether host glue, gadget core/QMU/EP0, dual-role switching, and debugfs support are compiled.

## Risks
Misaligned mode selection can compile out required glue while devicetree requests a different `dr_mode`. Dual-role depends on both host and gadget frameworks and may also require extcon or role-switch firmware descriptions at runtime.

## Test and Build Signals
Build signals include `mtu3.ko` or built-in support with object composition matching the selected mode. Runtime signals include probe forcing host or peripheral mode when corresponding Kconfig-only modes are selected.
