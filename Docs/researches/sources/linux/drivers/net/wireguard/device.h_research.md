# Research: sources/linux/drivers/net/wireguard/device.h

## Purpose
This header defines the central WireGuard per-interface object and queue helper structs shared across the driver.

## Important APIs/Data Structures
- `struct wg_device` is the root object for a WireGuard netdevice: it owns sockets, static identity, cookie checker, peer/index hash tables, allowed-IP trie, locks, peer/device lists, workqueues, packet queues, fwmark, listen port, and generation counters.
- `struct crypt_queue` combines a ptr-ring with per-CPU workers and a CPU cursor for encrypt/decrypt/handshake queues.
- `struct prev_queue` is the per-peer ordered queue used to preserve packet ordering across parallel crypto workers.
- `struct multicore_worker` pairs a generic pointer with a `work_struct`.
- `wg_device_init()` and `wg_device_uninit()` expose device subsystem registration to module init/exit.

## Control Flow
The header has no runtime logic, but its structs define ownership for `device.c`, queueing, send/receive workers, peer lookup, sockets, and netlink configuration. `wg_device` is allocated as `netdev_priv()` for each WireGuard netdevice and then initialized by `wg_newlink()`.

## Dependencies
It includes WireGuard noise, allowed-IP, peer lookup, and cookie definitions, plus Linux netdevice, workqueue, mutex, socket, and ptr-ring APIs.

## Integration Points
- Included by nearly every WireGuard implementation file that needs the per-device state.
- `wg_device.dev` links kernel netdevice operations to WireGuard private state.
- Queue fields are consumed by `queueing.c`, `send.c`, and `receive.c`; socket fields by `socket.c`; peer tables by `peer.c`, `peerlookup.c`, `noise.c`, and `netlink.c`.

## Risks
- Field lifetime is tightly coupled to teardown ordering in `wg_destruct()`.
- Locking rules are implicit in users: `device_update_lock` protects configuration/peer list changes, `socket_update_lock` protects socket replacement, and RCU protects socket/net pointers.
- Changes to `prev_queue` layout must preserve its intentional first-member compatibility with `struct sk_buff` links.

## Test/Build Signals
- Compile failures in most WireGuard files catch incompatible struct/API changes.
- Runtime coverage comes from interface create/destroy, peer add/remove, socket replacement, and packet queue activity.
