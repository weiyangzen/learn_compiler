# Research: sources/linux/drivers/net/can/usb/kvaser_usb/kvaser_usb_devlink.c

## Purpose
`kvaser_usb_devlink.c` adds devlink metadata and per-channel devlink port registration for the Kvaser USB driver. It exposes serial number, firmware version, hardware revision, and board ID when those values were discovered by the backend during probe.

## Important APIs and Data Structures
The main callback is `kvaser_usb_devlink_info_get()`, installed in `kvaser_usb_devlink_ops`. It reads `struct kvaser_usb` via `devlink_priv()` and reports data using `devlink_info_serial_number_put()`, `devlink_info_version_running_put()`, and `devlink_info_version_fixed_put()`.

`kvaser_usb_devlink_port_register()` initializes `struct devlink_port_attrs` with physical-port flavour and the CAN channel number, registers `priv->devlink_port`, and binds it to the netdevice with `SET_NETDEV_DEVLINK_PORT()`. `kvaser_usb_devlink_port_unregister()` removes the port.

## Control Flow
During Kvaser core probe, `devlink_alloc()` creates the parent devlink object before card discovery. After per-channel netdevice allocation, the core calls `kvaser_usb_devlink_port_register()` before `register_candev()`. After all channels are initialized, the core calls `devlink_register()`. During interface removal, channels are unregistered and `kvaser_usb_devlink_port_unregister()` is called before candev memory is freed, then the parent devlink is unregistered and freed.

When users request devlink info, `kvaser_usb_devlink_info_get()` conditionally emits fields only if the backend populated them. Board ID is emitted only when the EAN most-significant word matches the expected Kvaser prefix.

## Dependencies
This file depends on `kvaser_usb.h`, Linux netdevice definitions, and devlink APIs. It relies on `kvaser_usb_core.c` for allocation/lifetime and on Leaf/Hydra backend discovery code for populating serial, firmware version, hardware revision, and EAN fields.

## Integration Points
The exported `kvaser_usb_devlink_ops` is consumed by core probe. The port helpers are called from channel creation and removal. The metadata fields integrate backend USB command discovery with standard devlink user-space reporting.

## Risks
The string buffer is shared for all formatted fields; future longer identifiers could require a larger buffer. Devlink port registration must be unwound on channel registration failure to avoid stale devlink state. Board ID reporting assumes a specific EAN prefix and will intentionally suppress values that do not match it.

## Test and Build Signals
Build confirms `kvaser_usb_devlink_ops` and helper symbols are linked into the composite module. Runtime signals include `devlink dev info` showing serial, running firmware, board revision, and board ID on hardware that reports them, and per-channel devlink ports appearing and disappearing with USB connect/disconnect.
