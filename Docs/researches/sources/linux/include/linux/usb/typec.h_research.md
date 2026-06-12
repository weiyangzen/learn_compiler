# Research: sources/linux/include/linux/usb/typec.h

## Purpose
Defines the public USB Type-C class interface used by connector controller drivers, policy engines, alternate-mode drivers, and subsystem consumers to represent ports, partners, cables, plugs, roles, orientation, USB modes, and USB Power Delivery identity. It is the central contract for registering Type-C topology objects and publishing live connector state to the Type-C bus and sysfs-facing core.

## Important APIs/Data Structures
Key structures include `typec_capability`, `typec_operations`, `typec_partner_desc`, `typec_cable_desc`, `typec_plug_desc`, `typec_altmode_desc`, `usb_pd_identity`, `enter_usb_data`, and `typec_connector`. Exported APIs register and unregister ports, partners, cables, plugs, and alternate modes; set data, power, VCONN, power operation mode, orientation, USB mode, and PD associations; look up parsed role strings; and attach devices to connector abstractions.

## Control Flow
A controller creates a `typec_capability`, registers a `typec_port`, then reports attachment by registering partner, cable, plug, and alternate-mode objects as discovery completes. Policy decisions call the setters to update role, orientation, mode, PD revision, identity, and SVDM version. Optional `typec_operations` callbacks allow the class core or userspace-triggered requests to ask the controller to try role, data, VCONN, port type, and USB mode changes.

## Dependencies
Includes only `linux/types.h` and forward-declares device, fwnode, bus, PD, and Type-C object types. It depends on the Type-C class implementation for object lifetime, the device model for the bus, USB PD code for `usb_power_delivery`, and controller drivers for callbacks.

## Integration Points
Integrated by Type-C controller drivers, USB role switch code, mux and retimer code, alternate-mode drivers, and USB PD policy engines. The declarations in `typec_altmode.h`, `typec_mux.h`, and `typec_retimer.h` build on these core enums and opaque handles.

## Risks
State setters must reflect the physical connector state in the correct order; stale partners or cables can leave sysfs and driver state inconsistent. Role and mode callbacks may sleep or fail, so callers need error handling. PD revision, SVDM version, active cable, and plug-index details are easy to misreport and can affect alternate-mode entry.

## Test/Build Signals
Build coverage comes from compiling Type-C class users and controller drivers. Useful runtime signals are successful port registration, sysfs role/orientation changes, PD identity publication, alternate-mode registration, and role-swap or mode-entry tests with real Type-C hardware or emulation.
