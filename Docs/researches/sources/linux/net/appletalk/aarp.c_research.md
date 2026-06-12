# Research: sources/linux/net/appletalk/aarp.c

## Purpose
`aarp.c` implements AppleTalk Address Resolution Protocol for EtherTalk. It resolves AppleTalk network/node addresses to Ethernet addresses, queues DDP frames while resolution is pending, supports proxy AARP, and exposes optional proc output.

## Important APIs and Data Structures
`struct aarp_entry` stores a target AppleTalk address, device, hardware address, retry/expiry state, queued packets, proxy/probe status, and reference count. Three hash tables hold `resolved`, `unresolved`, and `proxies` entries, all protected by `aarp_lock`.

Public integration functions include `aarp_proto_init()`, `aarp_cleanup_module()`, `aarp_send_ddp()`, `aarp_probe_network()`, `aarp_proxy_probe_network()`, `aarp_proxy_remove()`, and `aarp_device_down()`. Sysctl tunables are global integers: expiry time, tick time, retransmit limit, and resolve time.

## Control Flow
Transmit starts in `aarp_send_ddp()`. LocalTalk and PPP are sent directly. Ethernet broadcast goes through the DDP datalink multicast address. Unicast Ethernet looks up a resolved entry, queues behind an unresolved entry, or allocates a new unresolved entry and sends an AARP request.

`aarp_expire_timeout()` periodically expires resolved/proxy entries, retransmits unresolved queries, and drops entries that exceed the retransmit limit. Incoming AARP SNAP frames enter `aarp_rcv()`, which validates the packet, handles probe conflict detection, resolves pending entries on replies, and sends replies for local or proxy-owned addresses.

## Dependencies
The file depends on AppleTalk DDP globals (`ddp_dl`, `aarp_dl`, interface lookup helpers), SNAP client registration, Ethernet helpers, network device notifiers, timers, seq_file proc support, and sk_buff queueing.

## Integration Points
`aarp_proto_init()` registers the AARP SNAP client and a netdevice notifier. `ddp.c` calls AARP init during AppleTalk module setup and calls cleanup during module exit. `aarp_send_ddp()` is exported for DDP transmit routing, and proc support contributes `aarp_seq_ops` to `/proc/net/atalk/arp`.

## Risks
All address tables share one rwlock and several paths run in softirq context with `GFP_ATOMIC` allocation. `unresolved_count` drives timer cadence and must remain consistent with unresolved table mutations. Proxy probing intentionally sleeps while temporarily dropping the write lock, so entry reference handling is critical.

## Test and Build Signals
Build signals include `CONFIG_ATALK` and optional `CONFIG_PROC_FS`. Runtime tests should cover AARP request/reply resolution, queued packet release, retransmit expiry, device down purges, proxy AARP add/remove, probe conflict detection, and `/proc/net/atalk/arp` iteration.
