# Research: sources/linux/include/linux/ceph/mon_client.h

## Purpose
Declares monitor-map storage and the monitor client that discovers cluster state, authenticates, subscribes to maps, and sends generic monitor requests such as statfs, version lookup, and blocklist updates.

## Important APIs/Data Structures
- `struct ceph_monmap` stores fsid, epoch, monitor count, and monitor entity instances.
- `struct ceph_mon_request` represents resendable monitor requests.
- `struct ceph_mon_generic_request` tracks tid, result, completion/callback, request/reply messages, and output union.
- `struct ceph_mon_client` owns auth messages, subscription state, current monitor, connection, generic request tree, and debugfs file.
- APIs include `ceph_monc_init()`, `ceph_monc_stop()`, `ceph_monc_want_map()`, `ceph_monc_got_map()`, `ceph_monc_wait_osdmap()`, `ceph_monc_do_statfs()`, and `ceph_monc_open_session()`.

## Control Flow
The client hunts monitors, opens a messenger session, validates auth, subscribes to map epochs, renews subscriptions, tracks outstanding generic requests by tid, and completes synchronous or async callers when replies arrive.

## Dependencies
Includes completion, kref, rbtree, and Ceph messenger types. It forward-declares `ceph_client`, mount args, and auth client.

## Integration Points
`struct ceph_client` embeds `ceph_mon_client`. OSD map acquisition, fsmap/mdsmap subscriptions, statfs, and blocklisting flow through this layer before OSD/MDS clients can operate reliably.

## Risks
Monitor hunting/backoff and subscription renewal are timing-sensitive. Generic request refs and rbtrees must be balanced on timeout, reply, and shutdown. Map epoch waits can hang if subscriptions are not renewed or replies are misrouted.

## Test/Build Signals
Build signals are missing monitor client symbols. Runtime tests should observe monitor failover, auth validation, map wait timeout, statfs replies, async callback completion, and clean shutdown with pending requests.
