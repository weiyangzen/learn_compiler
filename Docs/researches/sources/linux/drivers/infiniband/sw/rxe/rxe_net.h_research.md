# Research: sources/linux/drivers/infiniband/sw/rxe/rxe_net.h

## Purpose
`rxe_net.h` declares the RXE networking interface used by module setup, device creation, and teardown code. It keeps the public networking surface small and hides the UDP tunnel and netdevice notifier implementation in `rxe_net.c`.

## Important APIs/Data Structures
- `rxe_net_add(const char *ibdev_name, struct net_device *ndev)` creates an RXE RDMA device over a netdevice.
- `rxe_net_del(struct ib_device *dev)` releases namespace UDP tunnel references associated with an RXE device.
- `rxe_register_notifier()` registers the netdevice notifier.
- `rxe_net_init(struct net_device *ndev)` initializes per-namespace receive sockets.
- `rxe_net_exit()` unregisters the notifier during module exit.

## Control Flow
Callers include module or configuration paths that create an RXE device, initialize networking for the underlying netdevice, and later remove the device. The header exposes only high-level lifecycle functions; packet preparation and transmit helpers remain internal or are declared elsewhere.

## Dependencies
It includes kernel socket, IPv6 interface, and module headers because the declared networking functions operate on `struct net_device`, `struct ib_device`, and socket-related state.

## Integration Points
This header is consumed by RXE setup and teardown code and by files that need to initiate device registration over a netdevice. Its functions coordinate with `rxe_ns.h` per-netns socket storage and `rxe_verbs.h`/RDMA core object registration.

## Risks
The header itself is simple, but its API implies strict lifecycle ordering: namespace initialization must be available before socket creation, the notifier must be unregistered before module unload completes, and `rxe_net_del()` must match device unregister paths.

## Test/Build Signals
Build signals are compile-time linkage of RXE networking lifecycle calls. Runtime validation should include add/delete of RXE devices, module unload, and netdevice unregister events without leaked UDP tunnel sockets.
