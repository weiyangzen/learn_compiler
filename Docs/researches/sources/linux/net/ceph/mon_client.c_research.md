# Research: sources/linux/net/ceph/mon_client.c

## Purpose

`mon_client.c` implements the libceph monitor client. It builds and updates monitor maps, opens and reopens monitor sessions, performs authentication, manages map subscriptions, sends keepalives, handles monitor-originated maps, and implements generic monitor requests such as statfs, get-version, command acknowledgements, and blocklist additions.

## Important APIs/data structures

- Public lifecycle/session APIs: `ceph_monc_init()`, `ceph_monc_open_session()`, `ceph_monc_reopen_session()`, and `ceph_monc_stop()`.
- Map/subscription APIs: `ceph_monmap_contains()`, `ceph_monc_want_map()`, `ceph_monc_got_map()`, `ceph_monc_renew_subs()`, and `ceph_monc_wait_osdmap()`.
- Request APIs: `ceph_monc_do_statfs()`, `ceph_monc_get_version()`, `ceph_monc_get_version_async()`, and `ceph_monc_blocklist_add()`.
- Auth API: `ceph_monc_validate_auth()`.
- `struct ceph_mon_client` owns the monitor connection, monmap, auth client, preallocated auth/subscribe messages, delayed work, subscription array, generic request rb-tree, current monitor index, hunt/backoff state, and filesystem cluster id.
- `struct ceph_monmap` is allocated as a flexible array of monitor entity instances.
- `struct ceph_mon_generic_request` stores request/reply messages, tid, completion/callback, result fields, private data, and rb-tree node.
- `mon_con_ops` connects the monitor client to the shared messenger callbacks.

## Control flow

Initialization zeroes the monitor client, builds an initial monmap from mount/client options, initializes auth with desired key types, preallocates subscribe/auth messages, initializes the embedded `ceph_connection`, sets hunting state defaults, initializes delayed work, and prepares the generic request rb-tree.

Opening a session marks monmap and osdmap subscriptions, picks a random monitor, sets hunting state, backs off repeated hunts, opens the messenger connection, and queues a keepalive to keep the connection out of standby. In msgr1 mode it immediately builds and sends an auth hello message; in msgr2 mode auth is initiated through messenger v2 callbacks.

The delayed work loop is the monitor client's liveness engine. While hunting, it reopens sessions periodically. Once connected, it checks keepalive expiration, sends keepalives, validates/renews auth, reduces hunt backoff on healthy cycles, and renews legacy monitor subscriptions when stateful subscription support is missing.

Authentication has separate msgr1 message and msgr2 callback paths. `handle_auth_reply()` processes `CEPH_MSG_AUTH_REPLY` and may send another auth request or finish auth. Msgr2 callbacks provide auth request buffers, handle reply-more, handle done with session/connection secrets, and process bad-method replies. `finish_auth()` updates the messenger entity name with the authenticated global id, sends subscriptions, resends pending generic requests, and logs session establishment.

Subscriptions are encoded by `__send_subscribe()` from the `subs` array, including optional filesystem cluster suffix for MDS maps. Subscribe acks update `sub_renew_after` for legacy monitor renewal. Received monmaps are decoded with `ceph_monmap_decode()`, checked against the client's fsid, installed, and recorded via `__ceph_monc_got_map()`. OSD maps are delegated to the OSD client.

Generic monitor requests are registered in an rb-tree by tid, sent through the monitor connection, and completed by reply handlers. Synchronous callers wait on a completion and cancel if interrupted. Async get-version callers receive a callback. On reconnect, `__resend_generic_request()` revokes old request/reply state and resends all registered requests.

## Dependencies

This file depends on the shared messenger, Ceph auth subsystem, Ceph decode helpers, monitor and OSD protocol structures, rb-tree helper macros, delayed work, completions, random selection, jiffies timing, and client/global feature state. It calls into the OSD client for OSD map handling and latest-osdmap waiting. It relies on `ceph_msgr2()` to choose address types and auth flow.

## Integration points

The monitor client is a central coordinator for libceph startup and cluster state. It feeds monitor and OSD maps to the rest of the client, supplies monitor connection auth callbacks to messenger v2, uses messenger v1 auth messages for legacy connections, exposes state through `debugfs.c`, and provides exported APIs used by higher-level Ceph consumers to wait for maps, query versions, stat filesystems, and blocklist client addresses.

## Risks

Session hunting and reconnect behavior are correctness-critical: the client must avoid getting stuck on a failed monitor, must not drop outstanding generic requests, and must renew subscriptions after authentication or reconnect. The monitor map decoder is wire-facing and must reject oversized monitor counts, malformed address vectors, and wrong fsids. Generic requests rely on tid uniqueness and rb-tree lifetime rules; interrupted waits must cancel safely without racing replies. Preallocated message sizes for auth and subscriptions can be exceeded if protocol assumptions change. Delayed work, messenger work, and stop ordering are sensitive: `ceph_monc_stop()` closes the session, cancels delayed work, flushes the messenger queue, then destroys auth and messages to avoid use-after-free.

## Test/build signals

Useful test signals include successful initialization from configured monitor addresses, msgr1 and msgr2 authentication, monitor hunting across multiple monitors, keepalive timeout recovery, monmap replacement with fsid validation, subscription ack and renewal behavior, OSD map wait wakeups, statfs and get-version completion, async callback completion, interrupted generic request cancellation, command ack handling, blocklist fallback from `blocklist` to legacy `blacklist`, reconnect resending pending requests, and clean stop with an empty generic request tree. Build coverage should include monitor client exports, auth, messenger v1/v2, and OSD client integration.
