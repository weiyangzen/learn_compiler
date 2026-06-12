# Research: sources/linux/net/ceph/osd_client.c

## Purpose

This file implements the libceph OSD client: construction and encoding of OSD operations, OSD session/connection management, request submission and completion, map-change retry logic, watch/notify linger requests, OSD backoff handling, and connection callbacks. It is the main bridge between higher-level Ceph clients and distributed object storage daemons.

## Important APIs and Data Structures

- Request lifecycle APIs include `ceph_osdc_alloc_request()`, `ceph_osdc_get_request()`, `ceph_osdc_put_request()`, `ceph_osdc_alloc_messages()`, `ceph_osdc_new_request()`, `ceph_osdc_start_request()`, `ceph_osdc_cancel_request()`, `ceph_osdc_wait_request()`, `ceph_osdc_sync()`, and `ceph_osdc_call()`.
- Operation setup APIs include `osd_req_op_init()`, `osd_req_op_extent_init()`, `osd_req_op_extent_update()`, `osd_req_op_extent_dup_last()`, `osd_req_op_cls_init()`, `osd_req_op_xattr_init()`, `osd_req_op_alloc_hint_init()`, and the `osd_req_op_*_data_*()` helpers for pages, pagelists, bios, bvecs, and iterators.
- Watch/notify APIs include `ceph_osdc_watch()`, `ceph_osdc_unwatch()`, `ceph_osdc_notify()`, `ceph_osdc_notify_ack()`, `ceph_osdc_list_watchers()`, and `ceph_osdc_flush_notifies()`.
- Map/client management APIs include `ceph_osdc_handle_map()`, `ceph_osdc_maybe_request_map()`, `ceph_osdc_reopen_osds()`, `ceph_osdc_abort_requests()`, `ceph_osdc_clear_abort_err()`, `ceph_osdc_update_epoch_barrier()`, `ceph_osdc_init()`, `ceph_osdc_stop()`, `ceph_osdc_setup()`, and `ceph_osdc_cleanup()`.
- Core structures are `struct ceph_osd_client`, `struct ceph_osd_request`, `struct ceph_osd_req_op`, `struct ceph_osd_data`, `struct ceph_osd_request_target`, `struct ceph_osd`, `struct ceph_osd_linger_request`, `struct ceph_osd_backoff`, `struct ceph_spg_mapping`, and `struct ceph_sparse_read`.

## Control Flow

Request construction begins with `ceph_osdc_alloc_request()`, which allocates from a mempool, slab cache, or flexible allocation depending on operation count and caller preference. Callers initialize operation descriptors and attach data via `ceph_osd_data` variants. `ceph_osdc_alloc_messages()` counts request and reply data items, allocates OSD op/reply messages, and `encode_request_partial()` plus `encode_request_finish()` encode target, locator, object id, snap context, flags, and per-op payload metadata. `ceph_osdc_new_request()` is the high-level file-offset helper: it uses `ceph_calc_file_object_mapping()` to cap a file extent at an object boundary, initializes the selected op, names the target object from inode/object number, sets locator and snapshot state, and allocates messages.

Submission flows through `ceph_osdc_start_request()` and `submit_request()` into `__submit_request()`. The client calculates a target with `calc_target()`, possibly promoting the OSD client lock from read to write if pool existence or OSD creation requires it. It checks abort state, epoch barriers, pause flags, full-cluster/full-pool conditions, and whether the target OSD is known. It assigns a monotonically increasing tid atomically with linking to an OSD session, sends immediately when possible, completes with an error when required, or requests a newer map when routing is blocked.

Target calculation copies base object id/locator into target fields, applies read/write tier overlays, hashes the object locator into a PG through `osdmap.c`, obtains up and acting sets, detects interval changes/splits/forced resend conditions, applies pause/full checks, and chooses either the acting primary or a read replica based on balance/locality flags. Map changes drive `scan_requests()` and `kick_requests()`, which recalculate targets and resend or complete affected requests.

Completion starts in `handle_reply()` for OSD op replies or in abort/cancel paths. The request is unlinked from its OSD, message sends/receives are revoked, result and output lengths are decoded, sparse-read state can be populated, callbacks are queued on the completion workqueue, and waiters are completed. Map checks handle pool-does-not-exist cases by asking monitors for a newest map bound before returning `-ENOENT`.

Linger/watch/notify flow creates a `ceph_osd_linger_request`, registers it in client rbtrees, sends a watch or reconnect op, tracks ping and registration commit completion, handles watch notify and error work items, and cancels/reconnects when maps or connections change. Notify and notify-ack operations use pagelist-encoded payloads and wait queues to deliver responses or errors to callers.

Backoff flow decodes `MOSDBackoff` messages into hobject ranges scoped by `spgid`, stores them in per-OSD rbtrees, plugs affected requests, and sends unblock acknowledgements. OSD session flow creates, reopens, LRU-idles, closes, and frees `struct ceph_osd` objects around messenger connections and outstanding request/linger references.

## Dependencies

The file depends on `osdmap.c` for pool lookup, locator-to-PG mapping, acting/up set calculation, primary shard lookup, interval-change detection, map flags, and CRUSH locality. It uses `striper.c` for file-to-object mapping, `pagelist.c` for encoded variable payloads, `pagevec.c` for owned page-vector release, `snapshot.c` for snap context lifetime, and `string_table.c` for pool namespace strings. It also depends on the Ceph messenger, monitor client, auth authorizers, message pools, workqueues, rbtrees, lists, completions, rwsems, mutexes, atomics, and kernel block/iov/page APIs.

## Integration Points

Higher-level Ceph filesystem and block clients build object operations through the exported request/op helpers and wait for completion or callbacks. Monitor map delivery calls `ceph_osdc_handle_map()` to update routing state. Messenger connection callbacks dispatch OSD replies, maps, backoff messages, and watch notifications. The auth layer supplies OSD authorizers for connections. The OSD map and CRUSH locality machinery determine which OSD sessions this file opens and reuses.

## Risks

Concurrency is the largest risk: request rbtrees, OSD session lists, linger rbtrees, map checks, and backoff maps are protected by a mix of `osdc->lock`, per-OSD mutexes, linger mutexes, refs, completions, and workqueues. Incorrect lock promotion or refcount handling can lead to lost completions, use-after-free, or deadlock. Request data ownership is varied across pages, pagelists, bios, bvecs, and iterators, so release paths must match initialization. Map transitions can resend already-queued requests; message revoke logic limits stale replies but races remain subtle. Full/pause/epoch-barrier handling can intentionally stall requests, so missing map requests can hang callers. Binary reply/backoff decode paths must reject malformed payloads without corrupting request or backoff state. Linger/watch reconnect logic is stateful and sensitive to pool deletion, connection faults, and notify ordering.

## Test and Build Signals

Build signals include successful compilation of exported OSD client symbols, slab/mempool setup in `ceph_osdc_setup()`, and type compatibility with messenger, monitor, OSD map, and request op definitions. Runtime signals include successful Ceph reads/writes/class calls, correct object-boundary splitting, balanced request reference counts, no stuck `num_requests` during `ceph_osdc_sync()`, clean remapping after OSD map updates, expected `-ENOSPC` or pause behavior for full pools, watch/notify registration and reconnect success, sparse-read reply handling, and no lockdep/refcount warnings during connection faults or client shutdown.
