# Research: sources/linux/tools/net/ynl/lib/ynl.h

## Purpose

`ynl.h` is the public C header for YNL-generated clients. It exposes the socket lifecycle, error model, family descriptor ABI, dump iteration helpers, notification APIs, and a small parsed-string helper type.

## Important APIs and Data Structures

- `enum ynl_error_code` defines YNL-specific failures beyond errno, including internal errors, interrupted dumps, ACK/message expectation failures, invalid/missing attributes, unknown notifications, invalid responses, input errors, and sub-message selector failures.
- `struct ynl_error` carries the error code, optional bad-attribute offset, and a fixed-size human-readable message.
- `struct ynl_family` is generated per family and passed to `ynl_sock_create()`.
- `struct ynl_sock` is the wrapped netlink socket; its public member is `err`, while family, socket, buffers, multicast groups, notification queue, request policy, and active message state are private runtime fields.
- Public functions include `ynl_sock_create()`, `ynl_sock_destroy()`, `ynl_subscribe()`, `ynl_socket_get_fd()`, `ynl_ntf_check()`, `ynl_ntf_dequeue()`, and `ynl_ntf_free()`.
- `ynl_dump_foreach()` and `ynl_dump_empty()` provide public dump traversal over the private linked-list representation.

## Control Flow

Users create a socket with a generated `struct ynl_family`, execute generated operations that call into the private runtime, and inspect `ys->err` when an operation returns failure. Dump callers use `ynl_dump_empty()` or `ynl_dump_foreach()` to traverse the returned list. Notification users subscribe by group name, monitor the socket fd if desired, call `ynl_ntf_check()` to parse pending netlink messages, test `ynl_has_ntf()`, dequeue notifications, then free them with `ynl_ntf_free()`.

## Dependencies

The header includes Linux generic netlink and types headers plus `ynl-priv.h`. Although this is the public interface, it intentionally exposes some private layout because generated code and runtime helpers share the same socket object.

## Integration Points

Generated family headers expose concrete operation-specific request, response, dump, and notification types that rely on this runtime header. Application code integrates at this boundary by passing generated family descriptors into `ynl_sock_create()` and by using the dump and notification helper macros/functions.

## Risks

`struct ynl_sock` contains private fields but is fully visible, so external code could accidentally depend on unstable internals. `ynl_dump_foreach()` relies on GNU `typeof`, limiting portability outside the intended toolchain. Error messages are bounded by a fixed 512-byte buffer. Notification availability only reflects already parsed notifications, not unread data still queued in the kernel socket.

## Test and Build Signals

Build signals include generated C clients compiling against `ynl.h` and `ynl-priv.h`. Runtime signals include clean socket creation/destruction, populated `ys->err` after failures, correct dump iteration including empty dumps, successful multicast subscription, file descriptor polling compatibility, and notification dequeue/free without leaks.
