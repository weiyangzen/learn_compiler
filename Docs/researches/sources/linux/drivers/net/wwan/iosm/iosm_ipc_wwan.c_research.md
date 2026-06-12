# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_wwan.c

## Purpose
Implements IOSM WWAN network-device integration. It registers WWAN link operations, creates raw point-to-point netdevs for IP MUX sessions, sends uplink SKBs to the IOSM IMEM layer, receives downlink SKBs from the modem, and applies per-session TX flow control.

## Important APIs/Data Structures
Public APIs are `ipc_wwan_init`, `ipc_wwan_deinit`, `ipc_wwan_receive`, and `ipc_wwan_tx_flowctrl`. Internal data structures are `struct iosm_wwan` with an RCU-protected `sub_netlist` indexed by mux session, and `struct iosm_netdev_priv` with the WWAN context, netdev, interface ID, and IPC channel ID. Netdev ops are open, stop, and start_xmit; WWAN ops provide setup, newlink, and dellink.

## Control Flow
Initialization allocates `iosm_wwan` and registers WWAN ops with the default IP MUX session. `newlink` validates the interface ID, initializes private state, rejects duplicate sessions, registers the netdev, and publishes it through RCU. Opening a link asks IMEM to open the WWAN channel and starts the TX queue. Transmit validates the session, sends the SKB to `ipc_imem_sys_wwan_transmit`, updates stats on success, returns busy on `-EBUSY`, or frees/drops on other errors. Receive sets IP protocol from the first nibble, finds the session netdev under RCU, updates RX stats, and submits to `netif_rx`.

## Dependencies
Depends on Linux WWAN core, netdevice APIs, RCU, SKBs, raw-IP conventions, and IOSM IMEM WWAN open/close/transmit helpers. It uses IP MUX session constants from IOSM channel configuration.

## Integration Points
Bridges IOSM muxed modem data channels to the kernel network stack. The IMEM layer calls receive and flow-control functions; user space creates/deletes WWAN netdev links through WWAN/rtnetlink operations.

## Risks
`ipc_wwan_receive` inspects `skb->data[0]` without an explicit length check, relying on upstream packet validity. The `dss` parameter is currently unused. `ipc_wwan_link_transmit` returns `-EINVAL` as `netdev_tx_t` for invalid IDs, which is unusual for ndo_start_xmit. RCU publication and deletion are correct only if unregister paths preserve synchronization.

## Test/Build Signals
Builds with IOSM and WWAN core. Tests should create duplicate and valid mux links, open/close links, transmit success/busy/drop cases, receive IPv4/IPv6 packets, flow-control stop/wake behavior, and teardown with active netdevs.
