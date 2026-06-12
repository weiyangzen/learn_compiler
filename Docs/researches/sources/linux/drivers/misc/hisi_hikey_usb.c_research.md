# Research: sources/linux/drivers/misc/hisi_hikey_usb.c

## Purpose
Controls HiKey board USB hub, Type-C VBUS, and USB mux behavior. It can expose a hub-side `usb_role_switch` that relays requested roles to an underlying device role switch while managing GPIOs and a hub regulator.

## Important APIs/Data Structures
`struct hisi_hikey_usb` holds GPIO descriptors, hub regulator, hub and device role switches, current role, a mutex, work item, and device pointer. Key functions are `hub_power_ctrl()`, `usb_switch_ctrl()`, `usb_typec_power_ctrl()`, `relay_set_role_switch()`, `hub_usb_role_switch_set()`, `hisi_hikey_usb_of_role_switch()`, probe, and remove.

## Control Flow
Probe allocates state, initializes the mutex, obtains the `hub-vdd` regulator, and optionally configures role-switch support if `usb-role-switch` is present. Role-switch setup gets `otg-switch`, `typec-vbus`, optional `hub-reset-en`, obtains the downstream device role switch, initializes work, and registers the hub role switch. A set-role request stores the desired role and schedules work. The worker sequences power and mux state for none, host, or device, then calls `usb_role_switch_set_role()` on the downstream switch.

## Dependencies
Depends on GPIO descriptor APIs, regulator APIs, USB role-switch framework, device properties, platform OF matching, workqueues, and mutexes.

## Integration Points
Binds to `hisilicon,usbhub`. Device tree properties provide regulator/GPIO names and role-switch wiring. Downstream USB controller role switching is delegated through `dev_role_sw`.

## Risks
Remove unregisters and puts switches but does not cancel pending work, so teardown ordering depends on driver-core/device lifetime. Role switching must sequence hub power, Type-C VBUS, and mux values correctly to avoid back-power or wrong routing. Probe defers only when the regulator or downstream role switch requests it.

## Test/Build Signals
Build requires USB role-switch, regulator, GPIO, and OF support. Runtime signals include successful GPIO/regulator acquisition, hub role switch registration, correct regulator state changes, and role transitions observable on the physical USB path.
