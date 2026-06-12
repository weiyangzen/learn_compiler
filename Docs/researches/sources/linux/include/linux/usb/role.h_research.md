# Research: sources/linux/include/linux/usb/role.h

## Purpose
Defines the USB role-switch class API for switching ports between none, host, and device roles.

## Important APIs/Data Structures
`enum usb_role` defines `USB_ROLE_NONE`, `USB_ROLE_HOST`, and `USB_ROLE_DEVICE`. `struct usb_role_switch_desc` describes fwnode, set/get callbacks, driver data, module owner, and name. APIs include role set/get, switch get/put by device or fwnode, register/unregister, drvdata accessors, and `usb_role_string`. Stubs return errors or default values when role-switch support is disabled.

## Control Flow
A role-switch provider registers a switch with set/get callbacks. Consumers acquire it, call `usb_role_switch_set_role` to change roles, read current role, and release it. Firmware nodes allow connector or controller code to locate the correct switch.

## Dependencies
Depends on device/fwnode infrastructure and `CONFIG_USB_ROLE_SWITCH` in implementation.

## Integration Points
Integrates Type-C, extcon, dual-role controllers, muxes, and host/gadget controller activation policy.

## Risks
Role transitions must be serialized with controller and PHY state. Disabled stubs return `-EOPNOTSUPP` or neutral defaults, so callers must handle absent role-switch support. Wrong fwnode association can switch the wrong port.

## Test/Build Signals
Signals include provider registration, consumer lookup by device/fwnode, host/device/none transitions, sysfs-visible role state, disabled-Kconfig builds, and disconnect/removal lifetime handling.
