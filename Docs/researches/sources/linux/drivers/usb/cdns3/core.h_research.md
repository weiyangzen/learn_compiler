# Research: sources/linux/drivers/usb/cdns3/core.h

## Purpose
`core.h` defines the shared Cadence CDNS3/CDNSP core interfaces and the main controller state object used by the Cadence DRD, host, gadget, and platform glue code.

## Important APIs/Data Structures
`struct cdns_role_driver` abstracts one role with `start`, `stop`, optional `suspend`, optional `resume`, a name, and an active/inactive state flag. `struct cdns3_platform_data` carries glue callbacks and quirks such as `CDNS3_DEFAULT_PM_RUNTIME_ALLOW` and `CDNS3_DRD_SUSPEND_RESIDENCY_ENABLE`. `struct cdns` is the central state structure: register mappings for xHCI, device, and three OTG register layouts; resources; IRQs; role driver array; current `enum usb_role`; child platform devices; USB2/USB3 PHYs; role switch; runtime PM flags; spinlock; xHCI private data; APB timeout override; and gadget init callback.

## Control Flow
The header does not implement control flow, but it establishes contracts used by `core.c`: `cdns_init` initializes the controller, `cdns_remove` tears it down, `cdns_hw_role_switch` reacts to hardware ID/VBUS state, and PM helpers are available only when `CONFIG_PM_SLEEP` is enabled.

## Dependencies
It includes `<linux/usb/otg.h>` and `<linux/usb/role.h>` for mode and role types. It forward declares `struct cdns`, but also references register structs declared in `drd.h`; users typically include both headers in implementation files.

## Integration Points
Platform glue code fills `struct cdns` before calling `cdns_init`. Host code populates `roles[USB_ROLE_HOST]`; gadget code populates `roles[USB_ROLE_DEVICE]`; `core.c` creates the idle `USB_ROLE_NONE` entry. The role switch class uses `struct cdns` as driver data.

## Risks
Because `struct cdns` is shared across many subdrivers, lifetime and initialization ordering are critical. Register union fields are version-dependent; code must use `cdns->version` before selecting v0, v1, or CDNSP register layouts. Role array indexes use USB role enum values, so out-of-range roles are guarded in implementation but still a contract risk.

## Test/Build Signals
Compile success across host-only, gadget-only, and OTG configurations is the primary header signal. Runtime validation is indirect: successful platform probe, correct role registration, and PM callbacks accessing initialized locks and role driver slots.
