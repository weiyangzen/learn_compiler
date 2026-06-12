# Research: sources/linux/net/ipv4/tcp_ulp.c

## Purpose

`tcp_ulp.c` implements pluggable TCP upper layer protocol registration and attachment. ULP modules such as TLS can register named operations, be listed, autoloaded, attached to a TCP socket, updated after proto/write-space changes, and cleaned up at socket teardown.

## Important APIs/Data Structures

- `tcp_ulp_list` is the RCU-protected global list of registered `struct tcp_ulp_ops`.
- `tcp_ulp_list_lock` serializes registration and deregistration.
- `tcp_register_ulp()` and `tcp_unregister_ulp()` add and remove ULP implementations.
- `tcp_get_available_ulp()` formats registered names into a space-separated buffer.
- `tcp_set_ulp()` attaches a named ULP to a locked socket.
- `tcp_update_ulp()` and `tcp_cleanup_ulp()` forward update and release events to the attached ULP.

## Control Flow

Registration takes the spinlock, rejects duplicate names using `tcp_ulp_find()`, and inserts the ops with `list_add_tail_rcu()`. Deregistration removes the entry and then waits for `synchronize_rcu()` so readers finish before the module disappears.

Socket attachment begins in `tcp_set_ulp()`, which asserts socket ownership and calls `__tcp_ulp_find_autoload()`. That helper searches under RCU and, if modules are enabled and the caller has `CAP_NET_ADMIN`, requests `tcp-ulp-<name>` before searching again. A successful lookup takes a module reference.

`__tcp_set_ulp()` rejects sockets that already have a ULP, clears zero-copy support on socket objects, rejects listen sockets when the ULP lacks a clone method, calls the ULP `init()` method, and stores `icsk_ulp_ops` on success. On failure it drops the module reference. Cleanup calls the optional ULP `release()` hook, drops the module reference, and clears the pointer.

## Dependencies

The file depends on module support, list/RCU APIs, spinlocks, capability checks, `request_module()`, socket ownership assertions, and TCP `inet_connection_sock` ULP fields from `<net/tcp.h>`.

## Integration Points

- TCP setsockopt-style code calls `tcp_set_ulp()` to attach a named ULP.
- Socket cloning/listen paths depend on the ULP `clone` callback being present when attach is allowed on listening sockets.
- Protocol update and close paths call `tcp_update_ulp()` and `tcp_cleanup_ulp()`.
- Module autoload uses names of the form `tcp-ulp-<name>`.

## Risks

- ULP attachment is single-shot per socket; attempts to attach a second ULP return `-EEXIST`.
- Autoload is capability-gated; unprivileged callers may see `-ENOENT` even if a module could be loaded.
- `tcp_get_available_ulp()` warns if the supplied buffer is too small but still truncates by the snprintf progression.
- ULP modules must manage their own socket state correctly through init/update/release; this layer only stores ops and module refs.

## Test/Build Signals

- Tests should register duplicate and unique ULP names, list available ULPs, attach to established and listen sockets, verify module refcounts, and ensure cleanup calls release exactly once.
- With `CONFIG_MODULES`, autoload should request `tcp-ulp-<name>` only for capable callers.
- RCU debug and module unload tests are useful for deregistration safety.
