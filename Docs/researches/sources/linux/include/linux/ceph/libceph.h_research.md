# Research: sources/linux/include/linux/ceph/libceph.h

## Purpose
Defines the central kernel Ceph client object, mount/options parsing interfaces, snapshot contexts, shared red-black-tree helper macros, client lifecycle APIs, and page-vector utilities used by libceph consumers.

## Important APIs/Data Structures
- `struct ceph_options` stores feature flags, fsid, addresses, timeouts, read policy, connection modes, monitor list, auth key, and CRUSH locality roots.
- `struct ceph_client` embeds messenger, monitor client, and OSD client state.
- `struct ceph_snap_context` is refcounted snapshot metadata for writes.
- `DEFINE_RB_*` macros generate insert/delete/lookup helpers for rbtrees.
- Lifecycle APIs include `ceph_alloc_options()`, `ceph_parse_param()`, `ceph_create_client()`, `ceph_open_session()`, and `ceph_destroy_client()`.
- Page helpers allocate, release, copy, and zero page vectors.

## Control Flow
Options are allocated and parsed, a `ceph_client` is created with messenger/mon/OSD subclients, a session is opened through monitor/auth handshakes, and page/vector plus snap-context helpers support request construction. Teardown destroys options, subclients, and refs.

## Dependencies
Includes core kernel memory, filesystem, wait, writeback, and refcount headers plus Ceph `types.h`, `messenger.h`, `msgpool.h`, `mon_client.h`, `osd_client.h`, `ceph_fs.h`, and `string_table.h`.

## Integration Points
This is the public aggregation point for CephFS, RBD, and other in-kernel RADOS clients. It ties mount parsing to monitor discovery, auth, messenger connections, OSD maps, and debugfs state.

## Risks
Shared clients require exact option comparison; missed pointer/non-pointer fields can incorrectly reuse clients. Timeouts use jiffies and zero means no timeout through `ceph_timeout_jiffies()`. Rbtree macro misuse can BUG on duplicate or non-empty nodes.

## Test/Build Signals
Build signals include transitive include failures and missing lifecycle symbols. Runtime validation should cover option parsing/printing/comparison, fsid validation, session open/close, snap-context refcounts, and page-vector allocation failure paths.
