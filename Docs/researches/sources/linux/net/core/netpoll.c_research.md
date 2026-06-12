# Research: sources/linux/net/core/netpoll.c

## Purpose
`netpoll.c` provides a low-level packet transmission and polling framework used by network console, crash/debug, and dump paths that may need to send UDP packets in constrained contexts.

## Important APIs/Data Structures
- `struct netpoll` owns target device identity, local/remote IP and UDP endpoint data, remote MAC, a reserved SKB pool, and a refill work item.
- `struct netpoll_info` is per-netdevice state containing a device semaphore, queued TX SKBs, delayed TX work, RCU head, and refcount.
- `netpoll_poll_dev()` polls a device's controller/NAPI path and drains completion queues.
- `netpoll_send_skb()` and internal `__netpoll_send_skb()` transmit a prepared SKB with IRQs disabled.
- `netpoll_send_udp()` builds Ethernet/IP/UDP headers and sends a message.
- `__netpoll_setup()` creates or references `netpoll_info` and links it to a device.
- `netpoll_setup()` resolves/open/selects the device and local IP, then calls `__netpoll_setup()`.
- `netpoll_cleanup()`, `do_netpoll_cleanup()`, and `__netpoll_free()` release references and per-device netpoll state.

## Control Flow
Setup resolves the egress netdevice by name or MAC under RTNL, rejects slave devices, optionally opens a down device, waits for carrier, fills an unset local IPv4 or IPv6 address from the device, and attaches netpoll state. The per-device `npinfo` is RCU-published and refcounted so multiple `struct netpoll` users can share it.

Sending tries a direct transmit path first when the per-device queued TX list is empty and the current CPU is not already the NAPI poll owner. It locks the selected TX queue, calls `netdev_start_xmit()` via `netpoll_start_xmit()`, polls the device between retries, and queues the SKB to delayed work if direct transmit does not complete. UDP send allocates from normal atomic allocation or a reserved pool, pushes UDP, IPv4/IPv6, and Ethernet headers, computes checksums, and submits the SKB.

Polling uses a semaphore to exclude device open/close paths, refuses to poll while local TX queue ownership is active, calls optional `ndo_poll_controller()`, polls each NAPI instance with budget zero, and zaps per-CPU completion queues.

## Dependencies
The file depends on netdevice TX locking, NAPI internals, IPv4/IPv6 address state, UDP/IP checksum helpers, VLAN offload helpers, RCU, workqueues, RTNL, and driver optional ops `ndo_poll_controller`, `ndo_netpoll_setup`, and `ndo_netpoll_cleanup`.

## Integration Points
Netconsole and similar users construct `struct netpoll`, call `netpoll_setup()`, then send via `netpoll_send_udp()` or `netpoll_send_skb()`. Drivers can opt into setup/cleanup hooks or disable support with `IFF_DISABLE_NETPOLL`. The per-device `dev->npinfo` pointer affects NAPI locking behavior, and setup waits for pre-existing NAPI polls with `synchronize_rcu()`.

## Risks
This code runs in constrained contexts, so sleeping, lock ordering, and IRQ state are sensitive. Drivers that enable interrupts inside transmit or poll paths trigger warnings. SKB lifetime is delicate because direct, queued, and reserved-pool paths all meet. IPv6 local-address detection must use `ipv6_addr_any()`; the file has a specific helper to avoid misclassifying IPv6 addresses whose first IPv4-sized bytes are zero. Cleanup cannot synchronously cancel delayed work from RCU softirq context and therefore uses careful purge/cancel sequencing.

## Test/Build Signals
Runtime signals include successful netpoll setup on an up or force-opened device, automatic local IPv4/IPv6 selection, carrier timeout messages, no warnings about interrupts enabled in xmit, successful UDP transmission while IRQs are disabled, and clean refcounted teardown of `dev->npinfo`. Build signals include exported symbols for setup, send, poll, and cleanup APIs.
