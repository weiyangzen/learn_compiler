# Research: sources/linux/drivers/usb/dwc3/drd.c

## Purpose
`drd.c` implements DWC3 dual-role behavior. It supports three role-selection mechanisms: USB role-switch framework, extcon host cable notifications, and the controller OTG block/IRQ. It translates connector state into DWC3 host, device, or OTG role transitions driven by the common role-switch workqueue in `core.c`.

## Important APIs/Data Structures
The file uses `struct dwc3` fields such as `current_dr_role`, `desired_dr_role`, `current_otg_role`, `desired_otg_role`, `role_sw`, `edev`, `edev_nb`, `otg_irq`, and `otg_restart_host`. Public functions are `dwc3_drd_init()`, `dwc3_drd_exit()`, `dwc3_otg_init()`, `dwc3_otg_exit()`, `dwc3_otg_update()`, and `dwc3_otg_host_init()`. Internal helpers manage OTG event enable/disable/clear, OTG register initialization, host/device OTG flow setup/exit, extcon updates, role-switch callbacks, and OTG IRQ handling.

## Control Flow
`dwc3_drd_init()` first prefers the USB role-switch path when `"usb-role-switch"` is present and role-switch support is built. Otherwise it registers an extcon notifier if an extcon device is available. Without role switch or extcon, it configures the hardware OTG block, obtains an OTG IRQ, requests a threaded IRQ, initializes OTG registers, and queues OTG mode.

Role-switch `set()` converts `USB_ROLE_HOST`, `USB_ROLE_DEVICE`, or `USB_ROLE_NONE` into `GCTL.PrtCapDir` role values, calls glue `pre_set_role`, and queues `dwc3_set_mode()`. Extcon notifications do the same based on `EXTCON_USB_HOST`. The OTG IRQ handler clears OTG events and wakes the thread; the threaded handler restarts host if needed and queues OTG mode. `dwc3_otg_update()` reads `OSTS.CONIDSTS` unless told to ignore ID status, tears down the prior OTG sub-role, updates `current_otg_role`, then initializes host or gadget paths with OTG register setup, PHY mode changes, VBUS control, event-buffer setup/cleanup, and `dwc3_pre_set_role()`.

## Dependencies
The file depends on extcon, platform IRQ helpers, OF platform population for connector nodes, USB role switch, local DWC3 core/gadget APIs, and DWC3 OTG register definitions from `core.h`. Host and gadget init/exit are provided by other DWC3 compilation units through `core.h`.

## Integration Points
`core.c` calls `dwc3_drd_init()` during OTG mode initialization and `dwc3_drd_exit()` during mode exit. Debugfs can force `mode` changes through `dwc3_set_mode()`, so cleanup uses `current_dr_role` rather than assuming the initial DRD path. Platform glue can observe role changes through `dwc3_pre_set_role()`. Role-switch mode can populate connector child devices under the DWC3 node.

## Risks
Role changes cross interrupt, notifier, userspace, debugfs, runtime PM, and workqueue contexts. The split between `current_dr_role` and `current_otg_role` is subtle, especially when debugfs forces a non-OTG role. OTG event clearing appears to write the event value to `OEVTEN` in `dwc3_otg_clear_events()`, so this should be reviewed against hardware semantics if event handling changes. Host restart after OTG event is deferred to the threaded handler and depends on `otg_restart_host` under `dwc->lock`. Cleanup must unregister role-switch/extcon/IRQ and cancel work before resources disappear.

## Test/Build Signals
Build with `CONFIG_USB_DWC3_DUAL_ROLE`, plus separate coverage for `CONFIG_USB_ROLE_SWITCH` enabled/disabled and extcon present/absent. Runtime signals include successful role-switch registration, extcon-triggered host/device transitions, OTG IRQ handling with correct ID-based role selection, debugfs `mode` switching, correct VBUS behavior, and clean removal without pending `drd_work` or IRQ use-after-free.
