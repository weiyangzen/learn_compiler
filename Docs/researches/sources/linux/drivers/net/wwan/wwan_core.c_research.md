# Research: sources/linux/drivers/net/wwan/wwan_core.c

## Purpose
This file implements the Linux WWAN core. It provides WWAN parent device management, character-device ports for modem control channels, optional GNSS-backed NMEA ports, rtnetlink support for WWAN netdev links, debugfs root handling, and exported APIs used by WWAN drivers such as t7xx.

## Important APIs/data structures
Private `struct wwan_device` represents a WWAN device under the `wwan` class with an ID, refcount, optional netdev ops, and debugfs directory. Private `struct wwan_port` represents a WWAN port with type, start count, flags, ops, device, RX queue, waitqueue, locks, headroom/fragment sizing, and AT/GNSS-specific state. Exported APIs include `wwan_create_port`, `wwan_remove_port`, `wwan_port_rx`, `wwan_port_txon`, `wwan_port_txoff`, `wwan_port_get_drvdata`, `wwan_register_ops`, and `wwan_unregister_ops`.

## Control flow
Drivers create ports, which allocate or reference a parent WWAN device, initialize port state, and register either a character device or GNSS device. User open starts the port once, reads drain queued RX SKBs, writes fragment user data into one SKB chain with requested headroom, and calls driver TX callbacks. Rtnetlink allocation resolves the parent WWAN device by name, allocates netdev private data, and delegates newlink/dellink to driver ops when present. Module init registers the class, char device major, rtnetlink kind, and debugfs root.

## Dependencies
It depends on Linux class/device, IDA, char-device file ops, SKB queues, rtnetlink, netdevice allocation, debugfs, optional GNSS, termios/ioctl support, and UAPI WWAN attributes.

## Integration points
t7xx uses `wwan_create_port` for AT/MBIM/ADB/MIPC/fastboot ports, `wwan_port_rx` for received port data, `wwan_register_ops` for CCMNI netdev links, and debugfs helpers for trace relay directories.

## Risks
The global register lock protects WWAN device creation/removal and netdev ops registration; missing it could race parent reuse. Port removal sets `ops = NULL` under lock and wakes waiters, so fops must always handle unplug. Fragmented writes rely on driver support for SKB frag lists. AT ioctl support is intentionally minimal.

## Test/build signals
Signals include module/class registration, `/dev/wwan*` port creation, blocking/nonblocking read/write/poll behavior, port unplug wakeups, rtnetlink WWAN link create/delete, GNSS NMEA registration when enabled, and debugfs directory lifetime.
