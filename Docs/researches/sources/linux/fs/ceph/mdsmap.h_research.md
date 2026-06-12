# Research: sources/linux/fs/ceph/mdsmap.h

## Purpose

`mdsmap.h` declares the client-side representation of a CephFS MDS map and small accessors used by the MDS client. It limits the structure to fields the kernel client needs for request routing, session timeouts, file size/xattr limits, data pools, cluster health, fs name validation, and export-target reconnect behavior.

## Important APIs/Data Structures

- `struct ceph_mds_info` stores per-rank state: global id, entity address, MDS state, export target count, laggy flag, and export target rank list.
- `struct ceph_mdsmap` stores map epochs, root rank, session timeout/autoclose values, max file and xattr sizes, requested and actual active MDS counts, possible max rank, per-rank `m_info`, data pool ids, CAS pool id, enabled/damaged/laggy flags, and filesystem name.
- `ceph_mdsmap_get_addr()` returns the entity address for a rank or `NULL` if the rank is outside `possible_max_rank`.
- `ceph_mdsmap_get_state()` returns the rank state or `CEPH_MDS_STATE_DNE` for out-of-range ranks; it asserts the caller does not pass a negative rank.
- `ceph_mdsmap_is_laggy()` checks the laggy flag for an in-range rank.
- External functions declared here are `ceph_mdsmap_get_random_mds()`, `ceph_mdsmap_decode()`, `ceph_mdsmap_destroy()`, and `ceph_mdsmap_is_cluster_available()`.

## Control Flow

The header is intentionally passive. `mdsmap.c` fills a `struct ceph_mdsmap` from the wire. `mds_client.c` reads it through direct fields and inline helpers to choose MDS targets, open connections to rank addresses, decide whether to wait for maps, detect laggy ranks, open export target sessions, and update mount limits.

Inline helpers bound-check rank indexes against `possible_max_rank`, so callers can probe ranks represented by the current map without knowing whether the rank has active info.

## Dependencies

The header depends on Linux bug assertions and Ceph core types, especially `struct ceph_entity_addr`. It forward-declares `struct ceph_mds_client` for the decoder signature and relies on MDS state constants from Ceph protocol headers included transitively by Ceph types.

## Integration Points

- `mdsmap.c` implements all declared functions and owns allocation/freeing of dynamic arrays inside `struct ceph_mdsmap`.
- `mds_client.c` stores the current map in `struct ceph_mds_client`, uses rank addresses for `ceph_con_open()`, uses state/laggy checks for request routing and reconnect, and destroys old maps after swap.
- `metric.c` checks that a metric session's rank is active before sending metrics.
- Mount option and monitor-subscription paths depend on `m_fs_name`, epochs, and enabled/damaged status.

## Risks

- `ceph_mdsmap_get_state()` `BUG_ON`s negative rank input. Callers must validate negative hints before using the helper.
- Dynamic arrays in `struct ceph_mdsmap` require one matching `ceph_mdsmap_destroy()` call; partial decode failures must use the destroy helper.
- `possible_max_rank` can exceed active MDS count, so callers must not assume every rank below it has a usable address or active state.
- `m_max_xattr_size` defaults to zero when not provided, which forces synchronous SETXATTR behavior elsewhere; users should treat zero as a meaningful limit state rather than uninitialized data.

## Test/Build Signals

- Compile coverage should validate all users agree on `struct ceph_mdsmap` fields.
- Runtime signals include successful MDS connection address lookup, correct handling of out-of-range ranks, routing away from laggy ranks, and proper session timeout/autoclose behavior.
- Decoder tests should confirm that every allocated array declared here is freed by `ceph_mdsmap_destroy()`.
