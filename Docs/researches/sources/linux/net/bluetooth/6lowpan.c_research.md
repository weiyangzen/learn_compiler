# Research: sources/linux/net/bluetooth/6lowpan.c

## Purpose
`6lowpan.c` implements IPv6 over Bluetooth LE using 6LoWPAN compression. It creates virtual 6LoWPAN netdevices backed by LE L2CAP IPSP channels, exposes debugfs controls, and translates packets between Linux IPv6/6LoWPAN networking and Bluetooth L2CAP.

## Important APIs/data structures
Important local structures are `struct lowpan_peer`, `struct lowpan_btle_dev`, and the skb control block `struct skb_cb`. Key entry points are module init/exit, `bt_xmit()`, L2CAP callbacks in `bt_6lowpan_chan_ops`, debugfs handlers `lowpan_enable_set()` and `lowpan_control_write()`, and netdevice notifier `device_event()`.

## Control flow
Initialization creates `6lowpan_enable` and `6lowpan_control` debugfs files and registers a netdevice notifier. Enabling schedules work that disconnects stale peers if needed, updates `enable_6lowpan`, and creates a listening L2CAP IPSP channel. A connect command resolves an existing LE HCI/L2CAP connection and starts an outgoing IPSP channel. When an L2CAP channel becomes ready, the code finds or creates the per-HCI virtual netdevice, adds a peer, schedules neighbor notification, and opens the interface. TX starts at `bt_xmit()`, which unshares the skb, compresses IPv6 headers, resolves a unicast peer or clones to all peers for multicast, and sends through `l2cap_chan_send()`. RX starts at `chan_recv_cb()`, finds peer and netdev, then `recv_pkt()` handles raw IPv6 or IPHC-compressed packets and submits aligned skb copies to `netif_rx()`.

## Dependencies
It depends on netdevice, IPv6 routing/neighbour APIs, 6LoWPAN compression helpers, Bluetooth HCI core, and L2CAP channel APIs. In this subset it is built through `Makefile` as `bluetooth_6lowpan.o` and selected by `Kconfig` symbol `BT_6LOWPAN`.

## Integration points
The debugfs directory comes from the Bluetooth core's exported `bt_debugfs`. L2CAP provides channel lifecycle callbacks. The Linux 6LoWPAN layer provides `lowpan_register_netdev()` and compression/decompression. Netdevice unregister notifications remove entries from the global `bt_6lowpan_devices` list.

## Risks
Peer and device lifetime is delicate: global lists use RCU plus `devices_lock`, L2CAP channels have krefs, and the last peer triggers netdevice close/removal. Debugfs commands parse textual addresses and preserve one historical disconnect address-type quirk. TX runs in atomic contexts, so allocation flags and queuing behavior matter. Multicast clones are freed after send, so `send_pkt()` assumptions around L2CAP ownership need care.

## Test/build signals
Build requires `BT_LE`, `6LOWPAN`, and `BT_6LOWPAN`. Runtime signals include creating `bt%d`, successful debugfs enable/connect/disconnect, IPv6 packet counters rising, neighbor advertisements after peer addition, and clean unload with no remaining peers or notifier/list warnings.
