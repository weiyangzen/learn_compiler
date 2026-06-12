# Research: sources/linux/drivers/media/dvb-core/dvb_net.c

## Purpose

This file exposes DVB transport-stream data as Linux network interfaces. It supports MPE section decapsulation and ULE TS decapsulation, creates/removes `net_device` instances through DVB net ioctls, configures demux feeds and filters for selected PIDs/MAC addresses, and injects recovered Ethernet frames into the kernel networking stack.

## Important APIs/data structures

- `struct dvb_net_priv` is private per-netdev state: PID, host `dvb_net`, demux, section/TS feeds, section filters, multicast filters, RX mode, work items, feed type, ULE decoder state, continuity counter, current skb, and mutex.
- `struct dvb_net_ule_handle` is a stack-local decoder cursor used while processing a buffer of TS cells for ULE.
- Public lifecycle APIs are `dvb_net_init()` and `dvb_net_release()`, exported to DVB adapter code.
- Userspace net-control operations are handled through `dvb_net_fops` and `dvb_net_do_ioctl()` for `NET_ADD_IF`, `NET_GET_IF`, `NET_REMOVE_IF`, and old binary-compatible variants.
- Network-device operations are `dvb_net_open()`, `dvb_net_stop()`, `dvb_net_tx()`, multicast RX mode update, MAC-address update, and address validation.

## Control flow

`dvb_net_init()` initializes locks, clears interface slots, records the demux, and registers a `DVB_DEVICE_NET` control node. `NET_ADD_IF` checks privileges, pins the adapter module, allocates an interface slot and `net_device`, initializes `dvb_net_priv`, assigns a name and MAC address, initializes work items, and registers the netdev. `NET_REMOVE_IF` tears the netdev down if not in use and drops the module reference.

When a netdev opens, `dvb_net_feed_start()` allocates a demux feed based on feed type. MPE uses a section feed with CRC checking and optional MAC/multicast/promiscuous section filters. ULE uses a TS feed and a callback that decapsulates TS packets into ULE SNDUs. Closing the netdev calls `dvb_net_feed_stop()` to stop filtering, release filters, and release the demux feed.

MPE callbacks receive full sections, validate length and scrambling bits, handle optional LLC/SNAP, synthesize an Ethernet header, update stats, and call `netif_rx()`. ULE processing validates TS sync/TEI/scrambling, synchronizes on PUSI, checks continuity counters, reconstructs SNDUs across TS cells, verifies CRC32, applies destination MAC filtering when present, handles extension headers, creates or preserves Ethernet headers, updates stats, and injects the skb.

## Dependencies

The file depends on Linux netdev/ethernet/skbuff APIs, CRC32, workqueues, mutexes, user-copy helpers, capabilities, nospec array indexing, and DVB demux feed APIs from `media/dvb_demux.h`. It depends on `dvbdev.c` for the control device registration and generic open/release/usercopy behavior.

## Integration points

The control device appears as a DVB net node and is managed through DVB net ioctls. Each added interface is a Linux `net_device`, visible to standard networking tools. Demux integration is through `allocate_section_feed()`/`allocate_ts_feed()` and feed callbacks. Multicast and MAC changes are translated into demux filter restarts through scheduled work. `dvb_net_release()` is called by adapter teardown to remove all remaining interfaces and unregister the control device.

## Risks

The code has complex decoder state for ULE, including partial headers, continuity wrap, pointer fields, CRC coverage, extension headers, and current skb ownership; error paths must reset state and free skbs exactly once. `dvb_net_remove_if()` rejects busy interfaces but still calls `dvb_net_stop(net)`, so lifecycle assumptions around `priv->in_use` are important. Feed restart work races with device removal unless work is flushed in the right order. Privileged ioctls pin/unpin the adapter module per created interface, so add/remove error handling must remain balanced. MPE section filtering relies on MAC byte positions in DVB sections and must match demux filter semantics.

## Test/build signals

Build signals include successful compilation with network and DVB demux support. Runtime signals include `NET_ADD_IF` creating `dvbX_Y` or `dvbXYN` interfaces, correct `NET_GET_IF` PID/feed type, netdev open triggering demux feed start, netdev close releasing feeds, multicast/promiscuous mode changing filters, and `NET_REMOVE_IF` unregistering interfaces. Data-path tests should feed valid and invalid MPE sections, valid ULE SNDUs across one and multiple TS cells, CRC failures, TS discontinuities, multicast filtering, D-bit/no-destination ULE packets, and interface removal while work items are pending.
