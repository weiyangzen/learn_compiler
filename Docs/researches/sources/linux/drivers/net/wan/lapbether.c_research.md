# Research: sources/linux/drivers/net/wan/lapbether.c

## Purpose
`lapbether.c` implements a pseudo network driver that runs LAPB over Ethernet. It automatically creates `lapb%d` X.25-style netdevices for Ethernet devices, encapsulates LAPB frames in Ethernet frames with `ETH_P_DEC`, and presents X.25 pseudo-header events to upper layers.

## Important APIs/data structures
`struct lapbethdev` links an underlying Ethernet device to a LAPB/X.25 pseudo netdevice and stores the up flag, lock, RX queue, and NAPI instance. A global RCU-protected `lapbeth_devices` list maps Ethernet devices to lapbeth instances. `lapbeth_callbacks` provides LAPB connect/disconnect/data callbacks.

## Control flow
Module init registers a packet handler for `ETH_P_DEC` and a netdevice notifier. When an Ethernet device goes up, `lapbeth_new_device()` allocates a `lapb%d` device, computes needed headroom for pseudo-header, LAPB, length, and Ethernet headers, holds the Ethernet device, initializes NAPI/queues, registers the device, and adds it to the list. Ethernet receive strips a two-byte length field, trims the skb, and passes data to `lapb_data_received()`. LAPB data indications push a one-byte X.25 data pseudo header and schedule NAPI. TX from the pseudo device handles connect/disconnect pseudo packets through LAPB requests or sends data through `lapb_data_request()`. LAPB transmit callbacks prepend a two-byte length, build an Ethernet header to broadcast, and queue to the underlying Ethernet device.

## Dependencies
The driver depends on netdevice notifiers, packet handlers, RCU list traversal, LAPB APIs, X.25 type translation, NAPI, skb manipulation, Ethernet header helpers, and init-net-only operation.

## Integration points
It reacts to Ethernet `NETDEV_UP`, `NETDEV_GOING_DOWN`, `NETDEV_UNREGISTER`, and `NETDEV_PRE_TYPE_CHANGE` events. It registers and unregisters pseudo netdevices and blocks underlying type changes while a lapbeth device exists.

## Risks
It operates only in `init_net`, so non-init namespaces drop frames. The Ethernet destination is broadcast by default, which may be noisy or unsuitable in switched environments. Length fields are trusted after a minimal pull and then used to trim; malformed frames rely on skb trimming behavior. Device lifetime is coordinated with RCU, RTNL, and dev_hold/dev_put.

## Test/build signals
Signals include creation of `lapb%d` devices when Ethernet devices come up, `ETH_P_DEC` receive path activity, LAPB connect/disconnect pseudo events, NAPI delivery to X.25 upper layers, and teardown on Ethernet unregister.
