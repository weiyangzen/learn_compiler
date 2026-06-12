# Research: sources/linux/net/bluetooth/bnep/netdev.c

## Purpose
`netdev.c` implements the Ethernet netdevice operations for BNEP sessions. It bridges Linux network stack TX and multicast/protocol filter changes into the BNEP session thread.

## Important APIs/data structures
The public function is `bnep_net_setup()`. Local netdevice operations include open, close, set RX mode, set MAC address, TX timeout, and start_xmit. Optional helper paths implement multicast hash filtering and protocol filtering.

## Control flow
Opening and closing the netdevice start and stop the queue. `bnep_net_set_mc_list()` builds and queues a BNEP multicast filter control skb when multicast filtering is enabled. `bnep_net_xmit()` retrieves the `bnep_session` from netdev private data, drops packets that fail optional multicast or protocol filters, queues accepted skbs to the backing socket write queue, wakes the session thread, and stops the net queue when the socket write queue reaches `BNEP_TX_QUEUE_LEN`. `bnep_net_setup()` configures Ethernet defaults, MTU range, watchdog timeout, no TX skb sharing, and the `net_device_ops`.

## Dependencies
It depends on Ethernet netdevice helpers, Bluetooth/HCI/L2CAP headers, and `bnep.h`. Filter blocks are controlled by `CONFIG_BT_BNEP_MC_FILTER` and `CONFIG_BT_BNEP_PROTO_FILTER`.

## Integration points
`core.c` passes `bnep_net_setup()` to `alloc_netdev()` and the session thread later drains `sk_write_queue`. Remote filter requests handled in `core.c` update the same `bnep_session` filter fields used here on TX.

## Risks
TX occurs in a context where direct L2CAP send is avoided, so queueing and wakeups must be reliable. The multicast filter uses a compressed 64-bit hash and can allow collisions. Protocol filter parsing approximates `eth_type_trans()` and needs enough skb data for header access.

## Test/build signals
Runtime signals include `bnep%d` queue start/stop, packets appearing in `sk_write_queue`, `netif_stop_queue()` under backpressure, and expected packet drops when filters are enabled. Build should cover filter-enabled and filter-disabled configurations.
