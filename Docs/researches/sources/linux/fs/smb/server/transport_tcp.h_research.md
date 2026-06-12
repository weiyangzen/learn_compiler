# Research: sources/linux/fs/smb/server/transport_tcp.h

## Purpose
Declares the public TCP transport management functions used by KSMBD startup, IPC configuration, and connection cleanup paths.

## Important APIs/Data Structures
Exports `ksmbd_tcp_set_interfaces`, `ksmbd_find_netdev_name_iface_list`, `ksmbd_free_transport`, `ksmbd_tcp_init`, and `ksmbd_tcp_destroy`. It forward-references `struct interface` as an opaque listener/interface record.

## Control Flow
Callers configure interface names before listener creation, initialize the TCP transport to register netdevice notifications, and destroy it during shutdown. Interface lookups support netdevice event handling and duplicate detection in the implementation.

## Dependencies
The header relies on including contexts for `struct ksmbd_transport`. Implementation depends on Linux networking and KSMBD connection internals.

## Integration Points
Used by `transport_ipc.c` during startup configuration and by server lifecycle code that initializes and tears down transports. Per-connection cleanup eventually reaches transport free callbacks.

## Risks
The declaration `ksmbd_free_transport` must match an implementation provided outside this file set or through another translation unit; signature drift would break transport cleanup linkage. Interface names are mutable startup configuration data and must remain NUL-delimited as expected by `ksmbd_tcp_set_interfaces`.

## Test/Build Signals
Build linkage verifies exported signatures. Runtime signals include successful startup with no interface list, startup with explicit interface lists, and listener teardown without leaked sockets or kthreads.
