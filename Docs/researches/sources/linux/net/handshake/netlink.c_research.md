# Research: sources/linux/net/handshake/netlink.c

## Purpose
Implements handshake generic-netlink notification, ACCEPT/DONE command handling, per-network-namespace state, and module init/exit.

## Important APIs/Data Structures
- `handshake_genl_notify()` multicasts READY notifications to a protocol handler class.
- `handshake_genl_put()` constructs reply headers for protocol accept callbacks.
- `handshake_nl_accept_doit()` hands a pending socket fd to a user-space handler.
- `handshake_nl_done_doit()` completes an accepted request from a user-space fd/status report.
- `handshake_net_id` indexes per-net `struct handshake_net`.

## Control Flow
Notification checks protocol notify flag, listener presence, builds a `HANDSHAKE_CMD_READY` message, adds handler class, and multicasts to the protocol group. ACCEPT validates handler class, obtains the next pending request, prepares an fd for the socket, calls protocol `hp_accept()`, publishes the fd on success, and completes the request with error on failure. DONE validates socket fd, looks up the request in the socket hash, reads optional status, and calls `handshake_complete()`.

Per-net init computes a pending cap from physical memory, initializes lock/list/flags, and per-net exit marks the namespace draining, splices pending requests, and completes them with timeout. Module init initializes the request hash, registers the generic netlink family, then registers per-net state last; exit reverses the service.

## Dependencies
- Generated family from `genl.c`/`genl.h`.
- Request lifecycle helpers from `request.c`.
- Generic netlink, net namespace generic storage, socket fd helpers, and tracepoints.

## Integration Points
- User-space agents, such as `tlshd`, interact through ACCEPT and DONE.
- Protocol implementations provide `hp_accept()` and `hp_done()` hooks invoked here.
- `handshake_pernet()` is exported for KUnit visibility and used by request submission.

## Risks
- ACCEPT failure after fd preparation must complete the request and avoid leaking file references; the FD helper path is delicate.
- Per-net exit drains only unaccepted requests; accepted requests rely on socket close/destructor cleanup.
- Init order is intentional: per-net registration last keeps `handshake_net_id == 0` as a disabled-service sentinel.

## Test/Build Signals
- KUnit tests exercise `handshake_pernet()` indirectly and request list/hash behavior.
- Runtime tracepoints report accept, done, and error paths.
