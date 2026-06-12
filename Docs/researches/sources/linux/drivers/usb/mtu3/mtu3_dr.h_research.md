# Research: sources/linux/drivers/usb/mtu3/mtu3_dr.h

## Purpose
This header provides conditional declarations and inline stubs for MTU3 host, gadget, and dual-role integration helpers.

## Important APIs and Data Structures
It declares host helpers such as `ssusb_host_init()`, `ssusb_host_suspend()`, and `ssusb_wakeup_set()`, gadget helpers such as `ssusb_gadget_init()` and `ssusb_gadget_ip_sleep_check()`, and dual-role helpers such as `ssusb_otg_switch_init()`, `ssusb_mode_switch()`, `ssusb_set_vbus()`, and `ssusb_set_force_mode()`.

## Control Flow
When relevant Kconfig symbols are enabled, callers link to real implementations. Otherwise inline stubs return success or harmless defaults, allowing `mtu3_plat.c` to compile common logic regardless of selected mode.

## Dependencies
The header depends on Kconfig symbols `CONFIG_USB_MTU3_HOST`, `CONFIG_USB_MTU3_GADGET`, and `CONFIG_USB_MTU3_DUAL_ROLE`, plus types from `mtu3.h`.

## Integration Points
`mtu3_plat.c` uses these APIs for probe/remove and suspend/resume. `mtu3_debugfs.c` calls role and VBUS helpers when debugfs manual mode is available. The Makefile must include matching real objects when features are enabled.

## Risks
Stubbed helpers can hide unsupported runtime paths if platform mode selection is inconsistent with Kconfig. For example, a devicetree requesting OTG cannot function if dual-role code is compiled out.

## Test and Build Signals
Build signals include successful compilation across host-only, gadget-only, and dual-role configurations. Runtime signals include mode-specific probe paths calling real helpers only when their Kconfig support is present.
