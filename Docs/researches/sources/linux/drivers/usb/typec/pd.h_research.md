# Research: sources/linux/drivers/usb/typec/pd.h

## Purpose
This internal header declares the private USB Power Delivery class structures and init/exit functions used by the Type-C core implementation.

## Important APIs/Data Structures
- `struct usb_power_delivery` embeds a device and stores an ID, PD revision, and optional version.
- `struct usb_power_delivery_capabilities` embeds a device and records the owning PD object and Type-C role.
- `to_usb_power_delivery()` and `to_usb_power_delivery_capabilities()` provide container conversions from embedded devices.
- `usb_power_delivery_find()`, `usb_power_delivery_init()`, and `usb_power_delivery_exit()` are internal entry points implemented by `pd.c`.

## Control Flow
There is no executable control flow in this header. It supplies the structure layout used when `pd.c` allocates, registers, exposes, and releases PD class devices.

## Dependencies
It includes `linux/device.h` for `struct device` and `linux/usb/typec.h` for `enum typec_role`.

## Integration Points
The header is included by `pd.c` and by Type-C class code that needs to initialize or tear down the PD class. Public driver-facing declarations live in `linux/usb/pd.h`; this header is for internal Type-C core plumbing.

## Risks
Changing these structure layouts affects every private user that relies on `container_of()` conversions. The header deliberately does not expose locking or reference-count helpers; lifetime must be handled through device-core APIs in implementation files.

## Test/Build Signals
Successful builds should show no duplicate definitions with public PD headers. Any change here should be validated by compiling `pd.c` and Type-C class initialization code.
