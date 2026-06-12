# Research: sources/linux/net/tls/tls_toe.c

## Purpose
This file provides support for TLS TCP Offload Engine (TOE) devices that offload whole TLS records outside the normal kTLS software/device paths. It keeps a registry of TOE devices, lets a device claim eligible sockets during ULP init, and fans out hash/unhash events to registered TOE drivers.

## Important APIs/data structures
- `device_list` and `device_spinlock` protect the global list of registered `struct tls_toe_device` instances.
- `tls_toe_register_device()` and `tls_toe_unregister_device()` are exported for TOE drivers.
- `tls_toe_bypass()` probes registered devices through their `feature()` callback and, on success, creates a TLS context with both TX and RX set to `TLS_HW_RECORD`.
- `tls_toe_hash()` and `tls_toe_unhash()` wrap the original socket proto hash/unhash and call matching TOE device callbacks with kref protection.

## Control flow
- During TLS ULP attach, `tls_init()` can call `tls_toe_bypass()`. The first device whose `feature()` callback accepts the socket gets a TLS context, replaces `sk_destruct`, sets HW-record configuration, and updates socket proto/ops.
- On socket destruction, `tls_toe_sk_destruct()` invokes the saved destructor, clears ULP data, and frees the TLS context.
- Hashing first calls the saved lower proto hash, then each TOE device `hash()` callback. If any error occurs, `tls_toe_unhash()` rolls back.
- Unhashing calls every device `unhash()` callback and then the saved lower proto unhash.

## Dependencies
- Depends on `CONFIG_TLS_TOE`, `<net/tls_toe.h>`, TLS context helpers from `tls_main.c`, and `inet_connection_sock` ULP storage.
- Uses spinlocks for device-list traversal and krefs to keep drivers alive while callbacks run outside the list lock.

## Integration points
- `build_protos()` in `tls_main.c` installs `tls_toe_hash()` and `tls_toe_unhash()` for `TLS_HW_RECORD` sockets.
- TOE drivers integrate by registering `struct tls_toe_device` with feature/hash/unhash/release callbacks.
- The bypass path avoids normal SOL_TLS crypto setup and marks the socket as HW-record offloaded immediately.

## Risks
- `tls_toe_bypass()` runs under a spinlock but allocates a TLS context with `GFP_ATOMIC`; allocation failure silently leaves `rc == 0` and falls back to normal TLS attach behavior.
- Device callbacks are invoked after taking a kref and dropping the spinlock; device unregister must coordinate correctly with in-flight callbacks.
- `tls_toe_hash()` ORs callback errors and rolls back on any nonzero result, so drivers must return conventional zero/negative errno values.
- Socket destructor replacement must preserve the original destructor ordering and clear ULP data exactly once.

## Test/build signals
- Build requires `CONFIG_TLS_TOE` and at least one TOE provider to exercise runtime paths.
- Tests should register/unregister a dummy TOE device, verify feature-accepted sockets use `TLS_HW_RECORD`, and exercise hash/unhash rollback on device callback failure.
- Destruction tests should confirm TLS context release and original socket destructor invocation.
