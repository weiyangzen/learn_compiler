# Research: sources/linux/include/linux/wwan.h

## Purpose
This header declares the WWAN core driver-facing API for modem control ports and WWAN network device link management. It lets low-level modem transports expose character ports for protocols such as AT, MBIM, QMI, diagnostics, GNSS NMEA, ADB, and fastboot, and lets a parent modem device register netdev link operations.

## Important APIs/Data Structures
`enum wwan_port_type` enumerates supported protocol port classes and includes `WWAN_PORT_UNKNOWN` plus bounds values. `struct wwan_port_ops` supplies mandatory `start`, `stop`, and nonblocking `tx` callbacks, plus optional `tx_blocking` and `tx_poll` callbacks. `struct wwan_port_caps` describes transmit fragment length and reserved headroom. Port APIs include `wwan_create_port()`, `wwan_remove_port()`, `wwan_port_rx()`, `wwan_port_txoff()`, `wwan_port_txon()`, and `wwan_port_get_drvdata()`. Network APIs revolve around `struct wwan_netdev_priv`, `wwan_netdev_drvpriv()`, `WWAN_NO_DEFAULT_LINK`, `struct wwan_ops`, `wwan_register_ops()`, and `wwan_unregister_ops()`. Debugfs helpers are declared when `CONFIG_WWAN_DEBUGFS` is enabled and stubbed otherwise.

## Control Flow
A transport driver creates one or more WWAN ports with a shared parent device, a protocol type, callback table, capabilities, and driver data. The WWAN core exposes those ports to userspace and calls `start`, `stop`, and transmit callbacks as the character device is opened, closed, written, or polled. The low-level driver pushes received protocol frames upward through `wwan_port_rx()` and uses `wwan_port_txoff()` or `wwan_port_txon()` to update transmit flow control. For network links, the driver registers `struct wwan_ops` against the parent; the core allocates netdev private storage, calls `setup`, and then dispatches `newlink` and `dellink` for link creation and deletion.

## Dependencies
The header includes `linux/poll.h`, `linux/netdevice.h`, and `linux/types.h`, and forward-declares device, file, netlink extension, sk_buff, and wwan_port types. It depends on netdev private storage layout, sk_buff ownership conventions, netlink link management, and optional debugfs support via `struct dentry`.

## Integration Points
WWAN transport drivers use this interface to plug USB, PCI, MHI, or other modem components into the WWAN core. User-facing integration is through character devices for control/data ports and network devices for packet links. The parent `struct device` is the grouping key, so multiple ports and netdev operations for the same physical modem are associated by common parent identity.

## Risks
`wwan_port_ops.tx` is documented as nonblocking, so implementations that sleep or rely on large allocations can break callers. Flow-control mistakes can either stall userspace writers permanently or allow queue growth when device rings are full. Capabilities must match hardware fragmentation and headroom requirements or transmitted frames may be malformed. The flexible `drv_priv[]` area requires `priv_size` to be correct and aligned assumptions to remain valid. Debugfs helpers return `ERR_PTR(-ENODEV)` when disabled, so callers must treat the disabled case as an error pointer rather than a NULL directory.

## Test/Build Signals
Build coverage should include `CONFIG_WWAN` users with and without `CONFIG_WWAN_DEBUGFS`. Runtime signals include successful port creation/removal, open/close start-stop sequencing, TX callback behavior under poll and flow-control transitions, RX sk_buff delivery, netlink newlink/dellink paths, default-link suppression through `WWAN_NO_DEFAULT_LINK`, and cleanup when the parent device unregisters.
