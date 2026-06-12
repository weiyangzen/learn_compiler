# Research: sources/linux/drivers/hv/hv_utils_transport.h

## Purpose
`hv_utils_transport.h` declares the shared transport interface used by Hyper-V utility services that need userspace daemon communication, primarily KVP and VSS.

## Important APIs/Data Structures
- `enum hvutil_transport_mode` defines lifecycle/communication states: INIT, NETLINK, CHARDEV, and DESTROY.
- `struct hvutil_transport` stores mode, misc-device file operations, connector ID, global-list node, service callbacks, pending outgoing message buffer, wait queue, mutex, and release completion.
- `hvutil_transport_init()` creates a named transport with connector IDs and message/reset callbacks.
- `hvutil_transport_send()` sends a kernel-to-userspace message and can run a callback after userspace reads it.
- `hvutil_transport_destroy()` tears down the transport.

## Control Flow
The header itself has no runtime logic. It defines the contract implemented by `hv_utils_transport.c`: services initialize a transport, receive daemon messages through `on_msg`, receive reset notifications through `on_reset`, and send host-derived requests to userspace with `hvutil_transport_send()`.

## Dependencies
It depends on connector netlink declarations and misc-device declarations. Consumers must include Hyper-V service protocol structures separately.

## Integration Points
`hv_kvp.c` and `hv_snapshot.c` hold `struct hvutil_transport *` handles and use this API for daemon handshakes, request forwarding, and teardown. The interface abstracts whether userspace uses connector netlink or the misc character device.

## Risks
The `mode` field is stored as `int` rather than the enum type, so callers rely on implementation locking discipline in the C file. The structure embeds `file_operations`, so lifetime must outlive active file descriptors. Services must handle failed sends and reset callbacks because this transport intentionally represents daemon disconnects as transaction failures.

## Test/Build Signals
Signals include successful compilation of KVP/VSS with this header, correct misc-device names, connector IDs, and callback signatures matching the implementation.
