# Research: sources/linux/drivers/usb/dwc3/dwc3-rtk.c

## Purpose
`dwc3-rtk.c` is the Realtek DWC3 glue driver. It applies wrapper register workarounds, disables USB3 hardware for high-speed-only configurations, manages a Realtek USB2 role mux, registers an optional external role switch, and populates the child DWC3 core.

## Important APIs/data structures
`struct dwc3_rtk` stores the wrapper device, MMIO regions, optional PM base, child `struct dwc3`, current role, and role switch. `dwc3_rtk_init()` applies SoC-specific register programming and common wrapper setup. `switch_usb2_role()` writes Realtek USB2 PHY host/device switch bits. `switch_dwc3_role()` delegates to the child DWC3 role switch. `dwc3_rtk_setup_role_switch()` registers userspace-controllable role switching.

## Control flow
Probe maps the main wrapper region and optional PM region, then calls `dwc3_rtk_probe_dwc3_core()`. That initializes wrapper registers, populates child devices, finds the `snps,dwc3` platform device and its `struct dwc3`, derives initial role from `dr_mode`, optionally registers a role switch when the child has `usb-role-switch`, and programs the USB2 PHY switch. Role-set requests update `cur_role`, ask the child role switch to move, delay 10 ms, then update Realtek USB2 role bits. Resume reruns wrapper initialization and reapplies the current USB2 role.

## Dependencies
Depends on OF platform children, Realtek SoC identification through `sys_soc`, USB role switch, USB mode helpers, platform MMIO resources, and DWC3 core internals from `core.h`.

## Integration points
The compatible string is `realtek,rtd-dwc3`. The driver wraps a `snps,dwc3` child and coordinates with the child `dwc->role_sw` when present. It also declares soft dependencies on Realtek USB2/USB3 PHY modules.

## Risks
SoC workarounds are keyed by family/revision strings and can silently miss new revisions. Disabling USB3 depends on the child `maximum-speed` property. Role setting uses a fixed delay between child role switch and USB2 mux switch. Remove clears `rtk->dwc` before unregistering the role switch, so role-switch callbacks must not race removal.

## Test/build signals
Build requires role-switch conditionals, OF, sys_soc, and DWC3 internals. Runtime signals include correct SoC workaround logs, USB3 disable behavior for high-speed-only DT, child DWC3 discovery, role-switch get/set consistency, resume reinitialization, and USB enumeration in both host and peripheral roles.
