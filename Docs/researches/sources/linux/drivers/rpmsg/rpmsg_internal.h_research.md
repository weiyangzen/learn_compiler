# Research: sources/linux/drivers/rpmsg/rpmsg_internal.h

## Purpose
This header defines private rpmsg bus contracts shared by the core, transports, and helper drivers. It keeps backend operation tables and helper declarations out of the public rpmsg API.

## Important APIs and data structures
It defines `to_rpmsg_device()` and `to_rpmsg_driver()` container helpers, declares `rpmsg_class`, and defines `struct rpmsg_device_ops` plus `struct rpmsg_endpoint_ops`. Device ops cover backend channel creation, release, endpoint creation, and optional create/destroy announcements. Endpoint ops cover destroy, send, sendto, trysend, trysendto, poll, flow control, and MTU reporting. It also declares `rpmsg_find_device()`, `rpmsg_create_channel()`, and `rpmsg_release_channel()`.

## Control flow
There is no executable control flow beyond the inline helper `rpmsg_ctrldev_register_device()`, which registers an rpmsg device with the driver override `"rpmsg_ctrl"`. The header's function pointer tables define the dispatch path used by `rpmsg_core.c` wrappers into transport implementations.

## Dependencies
The header depends on `<linux/rpmsg.h>` and `<linux/poll.h>`. It assumes the public rpmsg types are available and that including files are part of the kernel rpmsg subsystem.

## Integration points
Transports such as virtio rpmsg, Qualcomm SMD, and GLINK provide `rpmsg_device_ops` and `rpmsg_endpoint_ops` implementations that are consumed by core helper functions and client drivers. Control-device creation is standardized through `rpmsg_ctrldev_register_device()`.

## Risks
The operation tables contain required and optional methods. A transport that omits a required operation will compile but fail at runtime through core wrapper checks or direct assumptions. Because this is an internal header, ABI stability is not promised, but all in-tree users must be updated consistently.

## Test and build signals
Build validation is broad: rpmsg core, char/control drivers, and transports must all agree on these structure definitions. Runtime validation is successful endpoint creation, send, poll, flow-control, and channel lifecycle behavior for each transport.
