# Research: sources/linux/net/psp/psp_sock.c

## Purpose
Maintains PSP socket associations and transmit validation for TCP sockets. It owns the lifetime of `struct psp_assoc`, installs PSP RX/TX state on sockets, carries association state to timewait sockets, and marks replies that can be considered decrypted.

## Important APIs/Data Structures
- `psp_dev_get_for_sock()` derives a PSP device from a socket dst device under RCU and takes a device reference.
- `struct psp_assoc` tracks device id, generation, version, RX/TX parsed keys, driver private data, refcount, RCU/work cleanup, and device list linkage.
- `psp_assoc_create()`, `psp_assoc_put()`, and internal RCU/work callbacks implement association lifetime.
- `psp_sock_assoc_set_rx()` binds an RX key association to a socket.
- `psp_sock_assoc_set_tx()` validates an existing RX association, asks the driver to add the TX key, updates TCP transmit validation, and adjusts MSS overhead.
- `psp_assocs_key_rotated()` moves active associations through previous/stale lists and invalidates stale generations.

## Control Flow
Device lookup reads the socket route and follows the underlying netdevice PSP pointer under RCU. RX setup allocates an association while the device lock is held, then locks the socket, rejects sockets that already have PSP state, stores the association with RCU assignment, and increments its refcount.

TX setup requires preexisting RX state on the same PSP device and matching PSP version. It rejects duplicate TX keys and scans TCP receive queues so previously queued segments are compatible. The driver receives a duplicated "dummy" association to discourage retaining the temporary pointer; driver-private data and TX key are copied back only after `tx_key_add()` succeeds. The socket transmit validation callback is then installed, TCP write collapse is fenced, upgrade sequence is recorded, and TCP header overhead/MSS are recomputed.

Cleanup uses `call_rcu()` followed by scheduled work so driver key deletion can take the device mutex outside the RCU callback. Timewait sockets take an extra association reference and inherit the transmit validator.

## Dependencies
Depends on TCP internals, socket locking, RCU, skb PSP extensions, destination/netdevice PSP pointers, PSP device operations, and helpers declared in `psp.h` and public PSP headers.

## Integration Points
Called by PSP netlink association handlers and by TCP/socket lifecycle hooks for freeing socket/timewait PSP state. Driver callbacks `tx_key_add()` and `tx_key_del()` are invoked through the owning PSP device.

## Risks
The main risks are lifetime and ordering: associations are visible through RCU while device removal and key rotation can move them across lists. TX setup mutates TCP header length and validation callbacks after driver programming, so partial failure handling must leave the socket unchanged. Receive queue compatibility checks are necessary to avoid mixing encrypted/plain segments. The TODO in key rotation notes sockets are not directly informed when stale.

## Test/Build Signals
Build requires TCP PSP fields and skb extension support. Runtime checks should cover RX-only association, duplicate RX rejection, TX without RX rejection, version/device mismatch, queued incompatible segment rejection, driver TX add failure rollback, key rotation stale marking, timewait association handoff/free, and `skb->decrypted` marking for replies.
