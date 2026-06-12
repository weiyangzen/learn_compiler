# Research: sources/linux/drivers/usb/typec/altmodes/displayport.c

## Purpose
This file implements the USB Type-C DisplayPort Alternate Mode driver. It negotiates entry, status updates, cable/port configuration, pin assignments, HPD/IRQ HPD notification, sysfs controls, DRM out-of-band hotplug events, and Type-C altmode driver registration.

## Important APIs/Data Structures
- `struct dp_altmode` stores current and cable-prime DP data, state machine state, HPD flags/counts, work item, lock, Type-C altmode pointers, plug-prime pointer, and DRM connector fwnode.
- `enum dp_state` drives asynchronous enter, status update, configure, and exit operations for SOP and SOP-prime.
- Sysfs attributes under `displayport`: `configuration`, `pin_assignment`, `hpd`, and `irq_hpd`.
- Type-C ops: `dp_altmode_attention()`, `dp_altmode_vdm()`, `dp_altmode_activate()`; cable ops: `dp_cable_altmode_vdm()`.
- Exported helpers: `dp_altmode_probe()` and `dp_altmode_remove()`.

## Control Flow
Probe verifies host data role and compatible pin assignments, allocates state, registers ops, attaches cable ops for SOP-prime if present, resolves the connector fwnode, and auto-enters when mode selection is not manual. Workqueue state sends Enter Mode, Status Update, Configure, or Exit VDMs to the partner/cable. Attention VDMs update status and may schedule configuration. ACK/NAK handling in VDM callbacks advances the state machine, notifies Type-C mux state, updates active state, and emits HPD/sysfs/DRM notifications.

## Dependencies
- Uses Type-C altmode, cable altmode, USB PD VDO, and DisplayPort VDO helper macros.
- Depends on DRM connector hotplug APIs and firmware node properties.
- Depends on mutexes, workqueues, sysfs, module infrastructure, and Kconfig `TYPEC_DP_ALTMODE`/`DRM`.

## Integration Points
- Registered as a `typec_altmode_driver` for `USB_TYPEC_DP_SID`.
- `nvidia.c` reuses `dp_altmode_probe()`/`remove()` for NVIDIA VirtualLink SVID.
- Type-C mux/retimer users receive `typec_altmode_notify()` modal-state updates.
- DRM connectors receive out-of-band hotplug events through the resolved fwnode.

## Risks
- DP configuration depends on correctly intersecting partner, port, and active-cable capabilities; mistakes can select invalid pin assignments.
- HPD and IRQ HPD ordering before configuration is subtle and tracked with pending flags.
- Workqueue state and VDM callbacks share `dp->state`; missed locking or forgotten `-EBUSY` handling can reorder negotiation.
- SOP-prime fallback drops cable handling and retries SOP configuration; this is compatibility-sensitive.

## Test/Build Signals
- Build requires `CONFIG_TYPEC_DP_ALTMODE` and DRM APIs.
- Runtime validation includes auto-enter, manual activation, status update, configure ACK/NAK, cable SOP-prime fallback, sysfs configuration/pin changes, HPD/IRQ HPD counters, and DRM hotplug notifications.
