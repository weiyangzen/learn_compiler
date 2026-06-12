# Research: sources/linux/drivers/net/amt.c

## Purpose
This file implements the Automatic Multicast Tunneling netdevice driver. It creates an `amt` rtnetlink link type that can act as an AMT gateway or relay, encapsulating multicast control/data traffic over UDP and maintaining group/source tunnel state.

## Important APIs/Data Structures
- `struct amt_dev`, `struct amt_tunnel_list`, `struct amt_group_node`, and `struct amt_source_node` are the main private state objects referenced throughout the driver.
- Hash helpers maintain group/source tables with RCU deletion and delayed garbage collection.
- `amt_netdev_ops` provides init, uninit, open, stop, and xmit hooks.
- `amt_link_ops` exposes rtnetlink creation, validation, deletion, and info dumping for kind `"amt"`.
- UDP tunnel callbacks `amt_rcv()` and `amt_err_lookup()` receive encapsulated AMT messages and ICMP errors.

## Control Flow
Module init registers a netdevice notifier, registers rtnetlink ops, creates a workqueue, and starts source garbage collection. New links validate required attributes, bind to an Ethernet lower device, set mode-specific MTU/headroom, register the netdevice, and link it as an upper. Opening creates a UDP tunnel socket and schedules gateway discovery/request or relay secret work. Transmit classifies packets into multicast data or membership updates; receive parses AMT message type and dispatches gateway or relay handlers, sometimes through an event workqueue. Stop cancels work, releases the UDP socket, drains events, clears tunnels/groups/sources, and resets readiness.

## Dependencies
The file depends on the netdevice core, rtnetlink link infrastructure, UDP tunnel sockets, IPv4 and optional IPv6 multicast/MLD/IGMP helpers, GRO cells, workqueues, RCU, siphash/randomness, and UAPI AMT attributes.

## Integration Points
Userspace creates devices with rtnetlink kind `amt` and attributes such as mode, lower link, local IP, discovery IP, ports, and max tunnels. The driver attaches above a stream Ethernet device, reacts to lower-device unregister/MTU changes, and exchanges AMT messages over UDP port defaults from IANA AMT.

## Risks
The driver has complex concurrent state: RCU hash tables, delayed work, socket callbacks, event queues, and netdevice teardown must stay ordered. Gateway mode rejects unexpected relay IPs, so stale `remote_ip` or discovery state can drop valid packets after topology changes. Group/source limits and event queue limits can cause drops under load. IPv6 behavior is compiled conditionally.

## Test/Build Signals
Build is controlled by `CONFIG_AMT` and its networking dependencies. Runtime signals include rtnetlink validation errors for missing/invalid attributes, netdevice notifier behavior on lower-device MTU/unregister events, UDP socket creation failures, packet drop counters, and debug messages keyed by AMT status/type/action strings.
