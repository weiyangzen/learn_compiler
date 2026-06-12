# Research: sources/linux/net/bluetooth/hidp/sock.c

## Purpose

`sock.c` implements the HIDP Bluetooth socket family glue. It creates raw HIDP sockets, handles HIDP ioctl commands from userspace, translates file descriptors and user structures into core HIDP connection operations, supports 32-bit compat ioctls, and registers/unregisters the HIDP protocol with the Bluetooth socket layer and procfs.

## Important APIs and Data Structures

- `hidp_sk_list` tracks active HIDP sockets for Bluetooth socket bookkeeping and procfs display.
- `hidp_sock_release()` unlinks a socket, orphans it, and drops the socket reference.
- `do_hidp_sock_ioctl()` handles native ioctl commands: add connection, delete connection, get connection list, and get connection info.
- `hidp_sock_compat_ioctl()` handles 32-bit userspace layout for `HIDPGETCONNLIST` and `HIDPCONNADD`.
- `hidp_sock_ops` defines the protocol operations; most normal socket operations are disabled with `sock_no_*` because HIDP sockets are ioctl control endpoints.
- `hidp_proto`, `hidp_sock_create()`, and `hidp_sock_family_ops` define allocation and registration with the Bluetooth protocol layer.
- `hidp_init_sockets()` and `hidp_cleanup_sockets()` are called by `core.c` module init/exit.

## Control Flow

Socket creation requires `SOCK_RAW`. `hidp_sock_create()` allocates a `bt_sock`, assigns HIDP socket ops, marks the socket unconnected, and links it into `hidp_sk_list`.

Ioctl handling switches on the HIDP command. Add/delete require `CAP_NET_ADMIN`. Add copies `hidp_connadd_req` from userspace, resolves the control and interrupt socket file descriptors with `sockfd_lookup()`, NUL-terminates the name, calls `hidp_connection_add()`, optionally copies the request back, and releases both socket fd references. Delete copies a `hidp_conndel_req` and calls `hidp_connection_del()`. List and info copy request structures, call core query helpers, and copy results back.

Compat ioctl handling reconstructs native structures for pointer-size-sensitive requests. `HIDPGETCONNLIST` extracts a 32-bit user pointer, and `HIDPCONNADD` converts `compat_uptr_t` report descriptor pointers before calling the same core add path.

Socket initialization registers the protocol object, registers `BTPROTO_HIDP` with Bluetooth sockets, then creates the `hidp` procfs entry. Cleanup reverses those registrations.

## Dependencies

- Bluetooth socket infrastructure: `bt_sock_alloc()`, `bt_sock_link()`, `bt_sock_unlink()`, `bt_sock_register()`, `bt_sock_unregister()`, and `struct bt_sock_list`.
- Kernel socket APIs: `sockfd_lookup()`, `sockfd_put()`, socket ops, protocol registration, and disabled socket operation helpers.
- User memory APIs: `copy_from_user()`, `copy_to_user()`, `get_user()`, `put_user()`, and compat pointer conversion.
- HIDP core APIs from `hidp.h`: connection add/delete/list/info.
- Capability checks through `capable(CAP_NET_ADMIN)`.

## Integration Points

- Provides the userspace control surface for `core.c`; no HIDP connection is created here directly.
- Registers as Bluetooth protocol `BTPROTO_HIDP`, matching the module alias in `core.c`.
- Exposes socket state through Bluetooth procfs under `hidp`.
- Uses already-connected L2CAP socket file descriptors supplied by userspace, then hands the resolved sockets to the core session layer.

## Risks

- Add/delete ioctls are privileged, but query ioctls are not. Any future sensitive session fields copied through query structs need permission review.
- File descriptor lookup and release must remain balanced on all error paths.
- Native and compat structure conversion must stay ABI-compatible with `hidp.h`; pointer truncation or missing name termination would affect 32-bit userspace.
- HIDP sockets intentionally do not implement send/recv/connect semantics. Adding normal socket behavior would need careful interaction with the ioctl-only control model.
- `hidp_init_sockets()` has a multi-step registration path; failures must unwind protocol registration exactly once.

## Test and Build Signals

- Build with and without `CONFIG_COMPAT` to cover both ioctl paths.
- Runtime tests should create a raw Bluetooth HIDP socket, verify unsupported socket types fail with `-ESOCKTNOSUPPORT`, and exercise add/delete/list/info ioctls.
- Permission tests should confirm unprivileged add/delete return `-EPERM` while list/info follow existing behavior.
- Registration tests should check `BTPROTO_HIDP` socket creation and `hidp` procfs entry creation, then cleanup without stale protocol registration.
