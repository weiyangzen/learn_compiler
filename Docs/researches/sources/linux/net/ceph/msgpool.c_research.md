# Research: sources/linux/net/ceph/msgpool.c

## Purpose

This file provides a small mempool-backed allocator for reusable Ceph messages.  It lets callers preallocate messages of a fixed type, front buffer size, and maximum data-item capacity so message allocation can succeed under memory pressure, while still falling back to fresh allocation if a caller requests a message larger than the pool was sized for.

## Important APIs/Data Structures

- `ceph_msgpool_init()` records message type/front/data-item sizing and creates a `mempool_t` using custom allocate/free callbacks.
- `ceph_msgpool_destroy()` destroys the underlying mempool.
- `ceph_msgpool_get()` returns a pooled message when the requested front length and data-item count fit; otherwise it warns and allocates a non-pooled message with `ceph_msg_new2()`.
- `ceph_msgpool_put()` resets reusable message fields and returns the message to the mempool.
- Internal `msgpool_alloc()` creates messages with `ceph_msg_new2()` and sets `msg->pool` so normal `ceph_msg_put()` release can return them to the pool.
- Internal `msgpool_free()` clears `msg->pool` and drops the message reference when the mempool itself frees elements.

## Control Flow

Pool initialization stores sizing metadata, creates the mempool, and assigns the debug name after successful creation.  Mempool element allocation calls `ceph_msg_new2()` with `can_fail=true`, logs success or failure, and tags the message with the pool pointer.  When a user asks for a message, `ceph_msgpool_get()` first validates the request against the pool dimensions.  Oversized requests emit a rate-limited warning, trigger a one-time warning, and allocate a fresh non-pooled message.  Fitting requests come from `mempool_alloc()` with `GFP_NOFS`.

Messages released through the normal Ceph message kref path are routed back to `ceph_msgpool_put()` when `m->pool` is non-null.  That function restores the front iov length and header front length to the pool's configured size, clears accumulated data length and item count, reinitializes the kref to one reference, and returns the object to the mempool.  Destroying the pool invokes `msgpool_free()` for retained elements, which clears the pool marker and drops the final message reference through `ceph_msg_put()`.

## Dependencies

This file depends on Linux mempool APIs, scheduler/types/vmalloc includes used by message allocation paths, and the shared messenger message API (`ceph_msg_new2()`, `ceph_msg_put()`, and `struct ceph_msg`).  It also uses Ceph debug logging and rate-limited kernel warnings.

## Integration Points

The pool is intended for Ceph subsystems that repeatedly allocate fixed-shape protocol messages and need reserve allocation behavior.  It integrates with the generic message lifetime in `messenger.c` by setting `msg->pool`; `ceph_msg_release()` checks that field and calls back into `ceph_msgpool_put()` instead of freeing the message.  Oversized fallback messages are deliberately not tagged with the pool, so their release follows the normal non-pooled free path.

## Risks

Pool sizing must match the largest expected message front and data-item count for the caller.  If it does not, oversized requests still work but lose mempool reserve guarantees and emit warnings.  `ceph_msgpool_put()` resets only selected reusable fields; callers must not leave additional per-message state that survives release in a way that affects the next user.  The pool name is assigned after `mempool_create()` succeeds, while allocation logging uses `pool->name`; if the mempool allocator runs before assignment, debug output may see an uninitialized name.  Destroying a pool while messages are still referenced would violate normal ownership expectations.

## Test/Build Signals

Build coverage should catch changes to `struct ceph_msg`, `ceph_msg_new2()`, and mempool callback signatures.  Runtime tests should cover pool init/destroy, get/put reuse, kref release returning a pooled message to the mempool, oversized fallback allocation and normal free, reset of `front.iov_len`, `hdr.front_len`, `data_length`, and `num_data_items`, and behavior under `GFP_NOFS` memory pressure where the mempool reserve is expected to matter.
