# Research: sources/linux/drivers/firewire/core-cdev.c

## Purpose
This file implements the `/dev/fw*` FireWire character device ABI. It provides open/read/ioctl/mmap/poll/release operations, userspace event queues, async request and response ioctls, address-region registration, config ROM descriptor management, isochronous context and resource management, cycle timer reads, stream/broadcast/PHY packet ioctls, and client cleanup.

## Important APIs/Data Structures
The exported integration surface is `fw_device_ops`, `fw_device_cdev_update()`, `fw_device_cdev_remove()`, and `fw_cdev_handle_phy_packet()`. Important internal structures are `struct client`, `client_resource`, resource wrappers for address handlers, outbound/inbound transactions, descriptors, and iso resources, plus event wrappers for bus reset, transactions, iso interrupts/resources, and PHY packets. `ioctl_handlers[]` maps FireWire cdev ioctl numbers to handler functions.

## Control Flow
Open resolves the minor through `fw_device_xa`, rejects shutdown devices, allocates a client, and initializes resource/event state. Reads block on the event queue and copy one queued event to userspace. `FW_CDEV_IOC_GET_INFO` registers the client for bus reset notifications and can return config ROM data. Request ioctls allocate resources, copy payloads, send async transactions, and queue completion events. Address allocation registers FireWire address handlers and inbound requests become client resources until userspace sends a response or deallocates. Iso ioctls create contexts, mmap buffers, queue packets, start/stop/flush contexts, and manage channel/bandwidth resources with delayed work. Release unregisters PHY/client links, destroys iso and DMA buffers, freezes resources, waits for outbound transactions, releases all resources, destroys the xarray, drains events, and drops the client reference.

## Dependencies
It depends on the FireWire core device state, transaction APIs, address handler APIs, iso buffer/context/resource APIs, Linux cdev/file operations, xarray, wait queues, spinlocks, mutexes, mmap page mapping, usercopy, compat pointers, and trace events. It is tightly coupled to the UAPI definitions in `<linux/firewire-cdev.h>`.

## Integration Points
`core-device.c` exposes these file operations on each `fw_device` and calls update/remove hooks on bus reset or shutdown. `core-transaction.c` calls `fw_cdev_handle_phy_packet()` for link-internal inbound packets. Userspace libraries and tools use the ioctl/event ABI for raw FireWire access, AV/C/FCP handling, iso streaming, and bus management operations.

## Risks
The visible source snapshot contains apparent duplicate lines in event union fields, response queueing, and broadcast request switch cases; those should be treated as build risks. Runtime risks include usercopy validation, event truncation on short reads, lifetime coupling between client resources and transaction callbacks, shutdown waits for outbound transactions, iso mmap single-buffer limitation, and access policy enforcement for local-node-only PHY packet ioctls. Because the ABI version gates event layouts, compatibility behavior must be preserved.

## Test/Build Signals
Build signals include successful `firewire-core.o` compilation with the cdev UAPI and compat ioctl support. Runtime signals include `/dev/fwN` open/read/poll behavior, bus reset events, successful raw async transactions, address handler request/response flow, iso mmap/queue/start/stop behavior, cycle timer reads, and clean release without leaked resources. UAPI layout KUnit tests in the directory complement this file.
