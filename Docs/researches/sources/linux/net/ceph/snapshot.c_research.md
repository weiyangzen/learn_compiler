# Research: sources/linux/net/ceph/snapshot.c

## Purpose

`snapshot.c` provides reference-counted allocation and lifetime helpers for Ceph snapshot contexts. A snapshot context records a snap sequence and an inline array of snapshot ids used by Ceph requests.

## Important APIs and Data Structures

- `struct ceph_snap_context` contains a refcount, `num_snaps`, caller-filled `seq`, and inline `snaps[]` array.
- `ceph_create_snap_context()` allocates a context sized for a requested number of snapshot ids and returns it with one reference.
- `ceph_get_snap_context()` increments the refcount when the pointer is non-null and returns the same pointer.
- `ceph_put_snap_context()` drops a reference and frees the context when the refcount reaches zero.

## Control Flow

Creation computes `sizeof(struct ceph_snap_context) + snap_count * sizeof(snaps[0])`, zero-allocates that memory, initializes the refcount to one, and records the snap count. The caller fills the sequence and snap id entries. Get and put are null-tolerant wrappers around `refcount_inc()` and `refcount_dec_and_test()`.

## Dependencies

The file depends on Ceph libceph snapshot definitions, kernel `refcount_t`, `kzalloc()`, `kfree()`, GFP allocation flags, and exported symbol support.

## Integration Points

`osd_client.c` stores a snapshot context reference in `struct ceph_osd_request`, encodes its sequence and snap ids into MOSDOp messages, and releases it when the request is freed. Higher-level Ceph code creates contexts representing snapshot visibility or write contexts and passes them into OSD request allocation.

## Risks

The inline array size is derived from unvalidated `snap_count`; callers must avoid overflow-sized counts. The helper does not initialize `seq` or individual `snaps[]`, so callers must fill them before use. Refcount discipline is external: using a context after `ceph_put_snap_context()` can race with free, and missing puts leak the variable-size allocation.

## Test and Build Signals

Build requires libceph headers and refcount APIs. Useful tests include zero-snapshot contexts, multi-snapshot allocation size, null-safe get/put calls, request encode paths with and without snap contexts, and final put freeing under request cleanup.
