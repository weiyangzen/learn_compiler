# Research: sources/linux/drivers/usb/cdns3/core.c

## Purpose
`core.c` is the central Cadence CDNS3/CDNSP dual-role core driver. It initializes the shared controller object, registers optional USB role-switch support, initializes DRD hardware, wires host/gadget/idle role drivers, dispatches hardware role changes, and handles suspend/resume recovery.

## Important APIs/Data Structures
The file exports `cdns_init`, `cdns_remove`, and, under PM sleep, `cdns_suspend`, `cdns_resume`, and `cdns_set_active`. Internally it manages `struct cdns_role_driver` instances through `cdns_role_start` and `cdns_role_stop`. `struct cdns` from `core.h` carries role driver slots indexed by `enum usb_role`, current role, role switch, platform data, IRQs, PHYs, and child host/gadget devices.

## Control Flow
Probe-time entry is `cdns_init`: set a 32-bit coherent DMA mask, initialize the mutex, optionally register a `usb_role_switch`, request the wakeup IRQ, initialize DRD registers with `cdns_drd_init`, then call `cdns_core_init_role`. Role initialization determines requested `dr_mode`, reconciles firmware/kernel configuration with strap-derived hardware mode, registers host/gadget drivers, updates DRD mode, starts idle, and then starts host, device, or hardware-selected OTG role. In OTG without userspace role switch, `cdns_hw_role_switch` reads ID/VBUS via `cdns_hw_role_state_machine`, stops the old role, starts the new role, and rolls back on failure.

## Dependencies
The file depends on `drd.c` for mode programming, ID/VBUS reads, power-loss detection, and host/device on/off transitions. It depends on `host.c` through `cdns_host_init` and on the selected gadget initializer stored in `cdns->gadget_init`. Linux dependencies include DMA mapping, platform devices, interrupts, runtime PM, and USB role switch APIs.

## Integration Points
Glue drivers allocate and populate `struct cdns`, resources, IRQ numbers, PHYs, and gadget init hooks before calling `cdns_init`. Host integration appears as an `xhci-hcd` child platform device. Gadget integration is abstracted through the gadget init function pointer and role driver registration. Wakeup IRQs resume the host child when the controller is in low-power mode.

## Risks
Role switching is stateful and partly lock-protected; role fields are updated before driver availability is checked, so error paths must leave a coherent role state. `pm_runtime_get_sync` return values are not checked in role switch helpers. Suspend/resume recovery depends on `cdns_power_is_lost` and current role; an incorrect power-loss indication can skip necessary DRD reprogramming or restart a stale role.

## Test/Build Signals
Build coverage comes from `CONFIG_USB_CDNS3_HOST`, `CONFIG_USB_CDNS3_GADGET`, `CONFIG_USB_CDNSP_HOST`, and `CONFIG_USB_CDNSP_GADGET` combinations. Runtime signals include successful probe message, role-switch sysfs/class behavior, OTG ID/VBUS changes causing role transitions, and suspend/resume tests with and without power loss.
