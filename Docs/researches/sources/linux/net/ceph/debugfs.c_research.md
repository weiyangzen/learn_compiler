# Research: sources/linux/net/ceph/debugfs.c

## Purpose

This file exposes selected libceph client state through debugfs when `CONFIG_DEBUG_FS` is enabled.  It creates a top-level `ceph` debugfs directory and per-client directories named from the cluster fsid and authenticated client id, then adds read-only seq-file entries for monitor state, OSD map state, OSD client requests, monitor map, and client options.  When debugfs support is disabled, the exported init and cleanup hooks compile down to no-ops.

## Important APIs/Data Structures

- `ceph_debugfs_init()` and `ceph_debugfs_cleanup()` manage the global `ceph_debugfs_dir`.
- `ceph_debugfs_client_init()` creates per-client files: `monc`, `osdc`, `monmap`, `osdmap`, and `client_options`.
- `ceph_debugfs_client_cleanup()` removes those dentries in reverse ownership order.
- `monmap_show()`, `osdmap_show()`, `monc_show()`, `osdc_show()`, and `client_options_show()` are seq-file producers wired up with `DEFINE_SHOW_ATTRIBUTE`.
- The reports read from `struct ceph_client`, `struct ceph_mon_client`, `struct ceph_osd_client`, `struct ceph_osdmap`, `struct ceph_pg_pool_info`, `struct ceph_osd_request`, `struct ceph_osd_linger_request`, and `struct ceph_osd_backoff`.
- Helper dump routines format placement identifiers, request targets, escaped object names, hobject ids, active OSD requests, linger requests, and OSD backoffs.

## Control Flow

Initialization starts with `ceph_debugfs_init()`, which creates `/sys/kernel/debug/ceph`.  For each client, `ceph_debugfs_client_init()` formats a stable directory name from `client->fsid` and `client->monc.auth->global_id`, then registers each seq-file endpoint with the client pointer as private data.

Each show function acquires the lock protecting the subsystem it reports.  `monmap_show()` locks `monc->mutex`, checks for a monitor map, prints the epoch, and prints each monitor entity and address.  `osdmap_show()` takes `osdc->lock` for read, prints the map epoch, barrier, flags, pool metadata, OSD address/state/weight/primary affinity/locality, and temporary/upmap mappings.  `monc_show()` locks the monitor client and prints subscription `have` and `want` state plus outstanding generic monitor requests.  `osdc_show()` takes the OSD client read lock, prints global request counts, then iterates OSD rb-trees and the homeless OSD bucket to dump normal requests, linger requests, and backoffs.

Cleanup removes the created files and directory.  Under `#else`, all public hooks are empty so callers can invoke them unconditionally.

## Dependencies

This file depends on Linux debugfs and seq-file APIs, libceph client structures, monitor-client structures, auth state, OSD map/client structures, rb-tree traversal helpers, and Ceph formatting helpers such as `ENTITY_NAME()`, `ceph_pr_addr()`, `ceph_osdmap_state_str()`, `ceph_get_primary_affinity()`, `ceph_get_crush_locality()`, `ceph_osd_op_name()`, and `ceph_print_client_options()`.

## Integration Points

The hooks are called by libceph client lifetime code outside this file.  The `monc` and `osdc` debugfs dentries are stored back into the monitor and OSD client objects.  The content integrates with the monitor client by exposing map subscription state and generic monitor requests, and with the OSD client by exposing OSD map state, active request queues, linger registrations, and backoff intervals.

## Risks

The debug output walks live kernel data structures, so lock coverage is critical.  The file uses `monc->mutex`, `osdc->lock`, and per-OSD mutexes, but it still depends on the wider Ceph code preserving object lifetime while debugfs files are open.  Output can be large for clusters with many OSDs, pools, requests, or mappings.  The directory name uses the auth global id, so initialization must occur after that value is valid.  Formatting of object names is careful to escape problematic bytes; future fields added to these structures need equivalent care before exposing them.

## Test/Build Signals

Build coverage depends on both `CONFIG_DEBUG_FS=y` and the Ceph client code being compiled.  Compile failures would surface through missing struct fields, changed helper signatures, or missing seq/debugfs APIs.  Runtime validation consists of mounting or initializing a Ceph client, inspecting `/sys/kernel/debug/ceph/<fsid>.client<id>/`, and reading `monc`, `osdc`, `monmap`, `osdmap`, and `client_options` while requests and map updates are active.  With `CONFIG_DEBUG_FS=n`, callers should still link because all hooks are provided as no-ops.
