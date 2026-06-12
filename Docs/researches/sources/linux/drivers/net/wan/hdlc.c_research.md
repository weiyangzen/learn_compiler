# Research: sources/linux/drivers/net/wan/hdlc.c

## Purpose
`hdlc.c` is the generic HDLC core used by WAN hardware drivers and HDLC protocol modules. It owns netdevice setup, protocol attach/detach, common transmit dispatch, carrier-driven protocol lifecycle, and packet demultiplexing for `ETH_P_HDLC`.

## Important APIs/data structures
The file manages a global linked list of `struct hdlc_proto` entries via `register_hdlc_protocol()` and `unregister_hdlc_protocol()`. Hardware drivers use exported helpers such as `alloc_hdlcdev()`, `unregister_hdlc_device()`, `hdlc_open()`, `hdlc_close()`, `hdlc_ioctl()`, `hdlc_start_xmit()`, `attach_hdlc_protocol()`, and `detach_hdlc_protocol()`. `struct hdlc_device` state is accessed through `dev_to_hdlc()` and contains the current protocol, protocol-private state, carrier/open flags, hardware `attach` and `xmit` hooks, and `state_lock`.

## Control flow
Module initialization registers a netdevice notifier and a packet handler for `ETH_P_HDLC`. Receive packets are accepted only for init-net devices marked `IFF_WAN_HDLC`, then forwarded to the attached protocol's `netif_rx`. Transmit calls either the protocol `xmit` hook or the hardware driver's `xmit`. `hdlc_open()` calls protocol `open`, starts the protocol if carrier is present, and marks the HDLC device open. Carrier `NETDEV_CHANGE` events call protocol `start` or `stop` while serialized under `state_lock`. `detach_hdlc_protocol()` notifies type-change listeners, calls protocol detach, drops the module reference, frees protocol state, and restores baseline HDLC netdevice fields.

## Dependencies
The implementation depends on Linux netdevice, notifier, packet handler, rtnetlink, module, and skb APIs plus `<linux/hdlc.h>`. It assumes protocol modules implement compatible `struct hdlc_proto` callbacks and hardware drivers fill the HDLC device operations.

## Integration points
WAN board drivers allocate HDLC netdevices through this core and route their `ndo_start_xmit` to `hdlc_start_xmit`. Protocol modules register themselves with `register_hdlc_protocol()` and are selected via `hdlc_ioctl()`. Netdevice notifiers coordinate type changes and carrier changes with the protocol layer.

## Risks
The core intentionally supports only `init_net`; packets from other namespaces are dropped. `BUG_ON(!hdlc->proto->netif_rx)` assumes a receive callback for attached protocols receiving HDLC frames. Protocol callbacks `start` and `stop` run under a spin lock, so they must avoid sleeping. Attach/detach relies on callers holding the right rtnl context for device type changes.

## Test/build signals
Build signals include exported-symbol users in WAN drivers and protocol modules. Runtime smoke signals are successful module load, protocol registration, `sethdlc` protocol changes, carrier logs, and packet delivery through the selected protocol.
