# Research: sources/linux/drivers/net/can/kvaser_pciefd/kvaser_pciefd_devlink.c

## Purpose
`kvaser_pciefd_devlink.c` supplies the devlink-facing support for the Kvaser PCIe FD driver. It exposes running firmware version information for the board and associates each CAN netdevice with a physical devlink port.

## Important APIs/data structures
The file defines `kvaser_pciefd_devlink_ops` with an `.info_get` callback and two helpers: `kvaser_pciefd_devlink_port_register()` and `kvaser_pciefd_devlink_port_unregister()`. It uses `devlink_priv()` to recover the board object, `devlink_info_version_running_put()` for firmware metadata, `devlink_port_attrs_set()` for physical port attributes, `devlink_port_register()`/`devlink_port_unregister()`, and `SET_NETDEV_DEVLINK_PORT()` to connect the netdevice to devlink.

## Control flow
During board probe, the core driver allocates devlink around the private Kvaser PCIe object. When devlink info is requested, `kvaser_pciefd_devlink_info_get()` formats `major.minor.build` into a small buffer only if the major firmware version is nonzero, then publishes it as `DEVLINK_INFO_VERSION_GENERIC_FW`. Per-channel setup calls the port-register helper with the CAN channel object; the helper marks the port as `DEVLINK_PORT_FLAVOUR_PHYSICAL`, uses the netdevice `dev_port` as the physical port number and devlink port index, and attaches the port to the netdevice. Removal unregisters the same port.

## Dependencies
This file depends on `kvaser_pciefd.h` for `struct kvaser_pciefd`, `struct kvaser_pciefd_can`, `priv_to_devlink()`, and stored firmware/channel data. It also depends on Linux netdevice and devlink APIs.

## Integration points
The core PCI driver calls these helpers when channel devices are created and destroyed. Userspace observes the result through `devlink info`, devlink port listings, and the netdevice-to-devlink-port association.

## Risks
Firmware info is omitted when `fw_version.major` is zero, so a missing board identity read in the core driver silently suppresses the version. Port registration uses `dev_port` as both the physical port number and registration index; it must remain unique across channels. A failed port registration during channel setup must be unwound by the caller or partially created CAN devices can leak.

## Test/build signals
The file should build with devlink support included by the kernel networking stack. Runtime validation is `devlink dev info` showing firmware for supported hardware, `devlink port` showing one physical port per CAN channel, and netdevices retaining their devlink port association until driver removal.
