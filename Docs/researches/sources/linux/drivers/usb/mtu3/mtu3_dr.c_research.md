# Research: sources/linux/drivers/usb/mtu3/mtu3_dr.c

## Purpose
This file implements MTU3 dual-role switching for port0. It coordinates host/device role changes using extcon, USB role switch, or manual debugfs triggers.

## Important APIs and Data Structures
It operates on `struct otg_switch_mtk` and `struct ssusb_mtk`. Public helpers include `ssusb_mode_switch()`, `ssusb_set_vbus()`, `ssusb_set_force_mode()`, `ssusb_otg_switch_init()`, and `ssusb_otg_switch_exit()`. Internal helpers switch U2/U3 port0 between host and device and queue role work.

## Control Flow
Initialization sets up role work, then chooses manual debugfs, USB role switch, or extcon registration. Role changes are funneled through `ssusb_set_mode()` into `ssusb_mode_sw_work()`. Switching to host forces IDDIG host mode, stops gadget hardware, switches port0, enables VBUS, and marks `is_host`. Switching to device forces device mode, disables VBUS, switches port0 to device, starts gadget hardware, and marks not host.

## Dependencies
The file depends on USB role-switch APIs, extcon, workqueues, regulators, runtime PM, MTU3 core start/stop, host/device port registers, and debugfs initialization hooks.

## Integration Points
`mtu3_plat.c` calls OTG switch init/exit when `dr_mode` is OTG. `mtu3_debugfs.c` calls `ssusb_mode_switch()` for manual mode and `ssusb_set_vbus()` for VBUS control. `mtu3_host.c` calls force-mode and VBUS helpers during host setup/cleanup.

## Risks
Role work uses asynchronous workqueue context, so callers must tolerate delayed switching. VBUS regulator control is optional but critical on platforms that need it. The default role for `USB_ROLE_NONE` is host unless firmware requests peripheral, which affects startup behavior.

## Test and Build Signals
Runtime signals include extcon ID notifications changing roles, role-switch get/set reporting current role, manual debugfs `mode` switching when enabled, correct VBUS toggling, gadget start/stop on role changes, xHCI host function on host role, and no role-work races during remove.
