# Research: sources/linux/net/handshake/request.c

## Purpose
Owns the lifetime of handshake requests: allocation, socket-to-request hashing, pending-list management, socket destructor chaining, submission, completion, and cancellation.

## Important APIs/Data Structures
- Global `rhashtable handshake_rhashtbl` maps `struct sock *` to `struct handshake_req`.
- `handshake_req_alloc()` validates a `handshake_proto` and allocates request plus private storage.
- `handshake_req_submit()` binds a request to a socket and queues it.
- `handshake_complete()` guarantees a single protocol done callback.
- `handshake_req_cancel()` races safely with completion.

## Control Flow
Allocation rejects NULL protocols, invalid handler classes, and missing accept/done callbacks. Submission validates socket and file, stores the socket, replaces `sk_destruct`, obtains per-net state, enforces pending cap and non-draining state, inserts into the rhashtable, queues on the pending list, sends a READY notification, and holds the socket. If any pre-queue error occurs, it restores the original destructor and destroys the request; if notification fails after queueing but the request is still pending, it removes and destroys it.

`handshake_req_next()` removes the first pending request matching a handler class. `handshake_complete()` uses `test_and_set_bit()` to call `hp_done()` and `sock_put()` only once. Cancellation finds the request by socket, removes it from pending if possible, marks it completed if not already done, and drops the socket reference. Socket destruction looks up the request, destroys it, then chains to the original destructor.

## Dependencies
- Rhashtable, socket reference counting, per-net handshake state, generic-netlink notification, and trace events.
- `handshake_net` locking from `handshake.h`.

## Integration Points
- Protocol adapters, notably `tlshd.c`, allocate and submit requests.
- Netlink ACCEPT/DONE code consumes queued requests and completes them.
- KUnit tests import several helpers via `EXPORT_SYMBOL_IF_KUNIT`.

## Risks
- Destructor replacement occurs before some validation; failure paths must restore `sk_destruct` correctly.
- Notification failure races with user-space accept; `remove_pending()` distinguishes whether the request is still queued.
- Request destruction removes the rhashtable entry; double completion/cancel relies on request flags and socket lifetime.

## Test/Build Signals
- `handshake-test.c` covers allocation fuzzing, bad submit arguments, lookup, max pending, duplicate submit, cancel before/after accept, cancel after done, and destroy callback behavior.
- Tracepoints provide runtime submit/cancel/complete diagnostics.
