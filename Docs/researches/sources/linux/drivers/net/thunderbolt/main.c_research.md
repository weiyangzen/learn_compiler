# Research: sources/linux/drivers/net/thunderbolt/main.c

## Purpose
`main.c` implements the Thunderbolt/USB4 network driver using the USB4NET, formerly Apple ThunderboltIP, protocol. It registers an XDomain service driver, creates an Ethernet netdevice per service, performs login/logout control messaging, allocates Thunderbolt DMA rings, fragments and reassembles packets into ThunderboltIP frames, handles NAPI receive polling, and exposes ethtool link information.

## Important APIs/data structures
Key protocol structures are `struct thunderbolt_ip_frame_header`, `struct thunderbolt_ip_header`, `struct thunderbolt_ip_login`, `struct thunderbolt_ip_login_response`, `struct thunderbolt_ip_logout`, and `struct thunderbolt_ip_status`. Runtime state lives in `struct tbnet`, which owns the service, xdomain, protocol handler, netdevice, NAPI object, stats, login state, work items, RX/TX rings, and frame counters.

Important callbacks and tables include `tbnet_netdev_ops`, `tbnet_ethtool_ops`, `tbnet_driver`, `tbnet_ids`, and PM ops from `DEFINE_SIMPLE_DEV_PM_OPS`. Core functions include `tbnet_probe()`, `tbnet_remove()`, `tbnet_open()`, `tbnet_stop()`, `tbnet_start_xmit()`, `tbnet_poll()`, `tbnet_handle_packet()`, `tbnet_connected_work()`, `tbnet_login_work()`, `tbnet_tear_down()`, and `tbnet_get_stats64()`.

## Control flow
Module initialization creates and registers the Thunderbolt network property directory, advertises protocol capabilities such as end-to-end flow control, frame IDs, and 64K frames, then registers the Thunderbolt service driver. Probe allocates an Ethernet netdevice, initializes `struct tbnet`, generates a stable local MAC address from XDomain data, installs netdev and ethtool ops, adds NAPI, registers a Thunderbolt protocol handler, and registers the netdevice.

Opening the netdevice starts login attempts. The login work sends ThunderboltIP login requests until both local and remote login state are established or retries expire. Control packet handling in `tbnet_handle_packet()` processes login, login response, logout, and status messages. Once connected, work allocates RX/TX buffers and rings, starts DMA, enables NAPI, and turns carrier on.

Transmit starts in `tbnet_start_xmit()`, calculates or fixes checksums, maps packet data into one or more Thunderbolt frames with `thunderbolt_ip_frame_header`, submits frames to the TX ring, and updates stats. Receive polling pulls completed RX frames, validates frame headers with `tbnet_check_frame()`, reassembles multi-frame packets into an skb, applies checksum/GRO handling, passes packets to the network stack, and replenishes RX buffers.

Stop, disconnect, shutdown, suspend, and remove paths cancel login, send logout where appropriate, stop carrier and queues, disable rings, free DMA buffers, unregister protocol handlers, and unregister/free the netdevice.

## Dependencies
The file depends on Thunderbolt/USB4 service, XDomain, property directory, protocol handler, path, and DMA ring APIs from `<linux/thunderbolt.h>`. It also uses netdevice, NAPI, ethtool, skbuff, checksum, highmem/page, jhash, UUID, workqueue, mutex, atomic, VLAN, and module APIs.

It depends on `trace.h` for tracepoints used around frame allocation/free, TX/RX frames, and skb handling. Build-time availability is controlled by `CONFIG_USB4_NET`.

## Integration points
The Thunderbolt bus integration is `tbnet_driver`, matching `TB_SERVICE("network", 1)`. The XDomain protocol integration uses `tb_register_protocol_handler()` with the ThunderboltIP UUID. The property directory integration advertises the network protocol and capability flags to peers.

The Linux networking integration is the registered Ethernet netdevice named `thunderbolt%d`, with open/stop/start_xmit/stats/MAC callbacks, ethtool link settings, NAPI receive processing, offload feature advertisement, and MTU up to 64K minus Ethernet header.

## Risks
Connection state is asynchronous and shared across control packets, delayed login work, connected work, disconnect work, netdevice open/stop, suspend/resume, and service removal. Locking around `login_sent`, `login_received`, and transmit paths must prevent stale DMA ring use after teardown.

DMA buffer ownership is high risk. RX and TX rings use page-backed frames, DMA directions, producer/consumer indexes, callbacks, and tracepoints; incorrect mapping, unmapping, or ring index handling can leak pages or corrupt packet data.

Fragmentation and reassembly depend on frame size, index, count, and optional frame IDs matching peer capabilities. Bad validation can accept corrupt multi-frame packets or lose synchronization. Checksum handling for large TSO-like packets must remain consistent with advertised offload features.

## Test/build signals
Build signals include successful `CONFIG_USB4_NET` compilation, tracepoint linkage, and callback signature compatibility for Thunderbolt service, PM, netdevice, NAPI, and ethtool APIs.

Runtime tests should cover module load/unload, property directory registration, service probe/remove, generated MAC stability, interface open/stop, login retry and timeout, successful peer login, logout, disconnect handling, suspend/resume, carrier changes, basic IPv4/IPv6 traffic, large MTU and TSO/GRO traffic, checksum offload, ring allocation failures, RX reassembly validation, TX ring full handling, and stats updates.
