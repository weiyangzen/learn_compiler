# Research: sources/linux/drivers/staging/greybus/authentication.c

## Purpose
`authentication.c` implements the Greybus Component Authentication Protocol userspace interface. It exposes one character device per authentication connection and maps ioctls to Greybus CAP operations for endpoint UID, IMS certificate retrieval, and authentication challenge/response.

## Important APIs/data structures
- `struct gb_cap` stores parent device, Greybus connection, kref, global list node, disabled flag, ioctl mutex, cdev, class device, and device number.
- Defines class `gb_authenticate` and allocates up to `U8_MAX` minors.
- Implements `gb_cap_connection_init()`, `gb_cap_connection_exit()`, `cap_init()`, and `cap_exit()`.
- Uses ioctl payload structs from `greybus_authentication.h`.

## Control flow
Connection init allocates CAP state, stores it on the connection, adds it to a global list, enables the connection, allocates a minor, registers a cdev, and creates `/dev/gb-authenticate-N`. Open looks up the cdev under a list lock and takes a kref. Ioctl serializes on `cap->mutex`, rejects new operations when disabled, runtime-resumes the bundle, performs the requested Greybus operation, copies results to userspace, and autosuspends. Connection exit destroys the device/cdev, marks disabled while waiting for in-flight ioctls, disables the connection, removes the object from the lookup list, and drops its reference.

## Dependencies
Depends on Greybus connection/operation/runtime PM APIs, Linux cdev/device class, ioctl/uaccess helpers, IDA, lists, mutexes, and krefs. It is part of the broader Greybus firmware/authentication support.

## Integration points
Firmware or interface-management code calls `gb_cap_connection_init()` and `gb_cap_connection_exit()` for CAP connections. Userspace integrates through the `gb_authenticate` character devices and CAP ioctls.

## Risks
Certificate and signature copy sizes derive from Greybus response payload size and are copied into ioctl struct buffers; correctness depends on protocol maximums matching userspace struct capacities. `get_cap()` searches by cdev pointer in a global list, so list lifetime and kref discipline are central. Ioctl operations are serialized per device, limiting concurrency but protecting disconnect.

## Test/build signals
Runtime signals include class registration, allocated minors, `/dev/gb-authenticate-*` nodes, successful CAP ioctls, and clean disconnect while file descriptors are open. Build signals include callers resolving CAP init/exit symbols.
