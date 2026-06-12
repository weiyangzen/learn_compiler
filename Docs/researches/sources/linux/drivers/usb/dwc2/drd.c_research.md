# Research: sources/linux/drivers/usb/dwc2/drd.c

## Purpose
`drd.c` implements DWC2 dual-role device role-switch support. It registers a `usb_role_switch`, controls override-valid bits for A-valid and B-valid signaling, starts host or gadget side behavior for selected roles, and handles suspend/resume/exit cleanup for the role switch.

## Important APIs/Data Structures
- Public APIs are `dwc2_drd_init`, `dwc2_drd_suspend`, `dwc2_drd_resume`, and `dwc2_drd_exit`.
- Static helpers include `dwc2_ovr_init`, `dwc2_ovr_avalid`, `dwc2_ovr_bvalid`, and `dwc2_drd_role_sw_set`.
- `usb_role_switch_desc` describes the switch with `.set = dwc2_drd_role_sw_set`, `.allow_userspace_control = true`, `.fwnode`, and default mode mapping.
- State is stored in `hsotg->role_sw`, `hsotg->role_sw_default_mode`, `hsotg->dr_mode`, `hsotg->dev`, and controller registers `GOTGCTL`/`GUSBCFG`.

## Control Flow
Initialization returns immediately unless `dr_mode` is OTG. It initializes override bits, maps a default role from `role_sw_default_mode`, fills a role-switch descriptor, and registers it. Role changes lock `hsotg->lock`, update override A/B valid bits for host, device, or none, and unlock. For host role it forces B-valid false and A-valid true, then starts HCD if currently in host mode. For device role it forces A-valid false and B-valid true, then connects gadget core if in device mode. For none/default role it applies the configured default mode. Suspend unregisters the role switch; resume reinitializes it only if the current role switch is absent. Exit unregisters and clears the pointer.

## Dependencies
The file depends on Linux USB role-switch APIs, delay helpers, local `core.h`, and DWC2 host/gadget functions declared there. It reads and writes DWC2 OTG control registers through `dwc2_readl`/`dwc2_writel`.

## Integration Points
`Kconfig` selects `USB_ROLE_SWITCH` when `USB_DWC2` is enabled, enabling this integration. Platform probe/resume calls `dwc2_drd_init`; suspend/remove paths call suspend/exit. User space or connector frameworks can request `USB_ROLE_HOST`, `USB_ROLE_DEVICE`, or `USB_ROLE_NONE` through the registered role switch. Host/gadget side effects call `dwc2_hcd_start` or `dwc2_hsotg_core_connect` when the current hardware mode matches.

## Risks
Role changes are register-sensitive and include short delays after override changes. The role switch is only registered for OTG `dr_mode`; fixed host/peripheral configurations bypass it. If the requested role and current hardware mode disagree, the code updates validity overrides but does not force an immediate mode switch beyond the existing hardware logic. Suspend unregisters the switch, so clients must tolerate it disappearing during PM transitions.

## Test/Build Signals
Build signals require `USB_DWC2_DUAL_ROLE` or OTG-capable configurations plus `USB_ROLE_SWITCH`. Runtime signals include successful `usb_role_switch_register`, role changes visible through connector/user-space role-switch interfaces, host start on host role when in host mode, gadget connect on device role when in device mode, and clean unregister/register across suspend and resume.
