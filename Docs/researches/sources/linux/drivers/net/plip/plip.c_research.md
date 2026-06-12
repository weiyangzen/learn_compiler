# Research: sources/linux/drivers/net/plip/plip.c

## Purpose
This file implements the PLIP network driver for LapLink-style parallel-port cables. It exposes Ethernet-like point-to-point net devices named `plipN`, moves packets over the parport data/status pins using the Crynwr nibble protocol, and handles both IRQ-driven and polling operation for ports without IRQs.

## Important APIs/Data Structures
- `struct net_local` is the per-device private state: work items, delayed poll timer, transmit/receive `struct plip_local` state, parport device pointer, timeout values, connection state, ownership flags, locks, and timer shutdown completion.
- `struct plip_local` tracks one packet state machine, including packet phase, nibble phase, length, byte index, checksum, current data byte, and skb.
- `enum plip_connection_state`, `enum plip_packet_state`, and `enum plip_nibble_state` drive the connection, packet, and two-nibble byte transfer state machines.
- `plip_netdev_ops` wires `ndo_open`, `ndo_stop`, `ndo_start_xmit`, `ndo_siocdevprivate`, MAC address setting, and address validation into the network stack.
- `plip_header_ops` rewrites Ethernet headers so PLIP can behave like a point-to-point Ethernet-shaped link.
- Module parameters `parport[]` and `timid` constrain which parallel ports are claimed.

## Control Flow
Initialization registers a `parport_driver`. When parport reports a matching port, `plip_attach()` allocates an Ethernet netdev, registers a parport device with `plip_preempt`, `plip_wakeup`, and `plip_interrupt` callbacks, initializes PLIP state, and registers the netdev.

`plip_open()` claims the parport, clears output data, enables parport interrupts or starts the poll timer for IRQ-less ports, resets packet state, and starts the netdev queue. `plip_tx_packet()` claims the port if needed, stops the queue, stores the skb in `snd_data`, moves the connection to `PLIP_CN_SEND`, and schedules `plip_bh()`.

`plip_bh()` dispatches through `connection_state_table`. Receive flow starts from `plip_interrupt()`, which recognizes the trigger pattern and schedules `plip_receive_packet()`. Transmit flow uses `plip_send_packet()` to trigger the peer, send length bytes, payload bytes, and checksum. Both directions use `plip_send()` and `plip_receive()` to transfer one byte as two handshaken nibbles. `plip_bh_timeout_error()` retries short timeouts and otherwise tears down the current packet, disables interrupts, stops the queue, and enters `PLIP_CN_ERROR` until the port settles.

## Dependencies
- Parallel-port core APIs: `parport_register_driver`, `parport_register_dev_model`, `parport_claim`, `parport_release`, `parport_unregister_device`, and port `ops` for status/data/IRQ access.
- Network core APIs: `alloc_etherdev`, `register_netdev`, `netif_start_queue`, `netif_stop_queue`, `netif_rx`, netdev stats, and Ethernet header helpers.
- Workqueue and delayed-work APIs for bottom-half execution and IRQ-less polling.
- IPv4 interface state via `__in_dev_get_rtnl()` and `__in_dev_get_rcu()` for PLIP address rewriting.

## Integration Points
- The driver integrates with parport as a sharable port client that can be preempted only when no PLIP transaction is active.
- It integrates with the network stack as an `ARPHRD_ETHER`-shaped point-to-point device using Ethernet header construction and protocol classification.
- `SIOCDEVPLIP` exposes `PLIP_GET_TIMEOUT` and `PLIP_SET_TIMEOUT` through `ndo_siocdevprivate`; setting timeouts requires `CAP_NET_ADMIN`.
- Built-in boot parameters are parsed through `__setup("plip=", plip_setup)`.

## Risks
- The protocol depends on precise busy-wait handshakes and balanced IRQ enable/disable calls; timeout and collision paths are especially sensitive.
- IRQ-less mode repeatedly schedules delayed work and is explicitly inefficient.
- Packet length and checksum are validated, but transfer stalls can still leave partially allocated skbs that must be freed on every error path.
- Parport sharing relies on `port_owner` and `should_relinquish` state; mistakes can leak ownership or release the bus during an active transfer.
- Address rewriting depends on the first IPv4 address and may not reflect later addressing expectations.

## Test/Build Signals
- Build requires the Linux networking, Ethernet, workqueue, and parport infrastructure used by the included headers.
- Useful runtime signals are netdev registration messages for each `plipN`, successful interface up/down cycles, transmission with no `transmit timeout` or `receive timeout` warnings, and increasing `rx_packets`/`tx_packets`.
- Error-path coverage should include bogus length, checksum failure, collisions during simultaneous send/receive, parport preemption, and no-IRQ polling mode.
