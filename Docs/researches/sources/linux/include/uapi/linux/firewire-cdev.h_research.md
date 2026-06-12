# Research: sources/linux/include/uapi/linux/firewire-cdev.h

## Purpose
This header defines the FireWire character-device ABI. It lets userspace observe bus events, perform asynchronous transactions, allocate local address ranges, manage configuration ROM descriptors, run isochronous I/O, allocate isochronous resources, and send or receive PHY packets.

## Important APIs/Data Structures
Event structs include `fw_cdev_event_common`, bus reset, response/response2, request/request2/request3, iso interrupt, iso resource, and PHY packet variants. Ioctls include `FW_CDEV_IOC_GET_INFO`, `SEND_REQUEST`, `ALLOCATE`, `SEND_RESPONSE`, `INITIATE_BUS_RESET`, descriptor add/remove, iso context queue/start/stop/flush, cycle timer reads, iso resource allocation, stream packet send, PHY packet send/receive, and iso channel selection. Operational structs include `fw_cdev_get_info`, `fw_cdev_send_request`, `fw_cdev_send_response`, `fw_cdev_allocate`, `fw_cdev_create_iso_context`, `fw_cdev_iso_packet`, `fw_cdev_queue_iso`, and `fw_cdev_allocate_iso_resource`.

## Control Flow
Userspace opens a FireWire cdev, calls ioctls to configure transactions or contexts, and reads variable event records from the fd. Many operations complete asynchronously by returning a closure in a later event.

## Dependencies
It includes `linux/ioctl.h`, `linux/types.h`, and `linux/firewire-constants.h` for ioctl encoding, fixed-width types, transaction codes, response codes, speeds, and acknowledgements.

## Integration Points
It integrates with the FireWire core, OHCI controllers, config ROM management, isochronous resource manager state, mmap DMA buffers, and userspace AV/C, storage, and diagnostic tools.

## Risks
This ABI has versioned event variants; clients must negotiate or tolerate older layouts. Several structs contain userspace pointers, flexible arrays, and host-endian quadlets. Bus generation values and node IDs can become stale after bus resets.

## Test/Build Signals
Signals include UAPI compilation, firewire cdev ioctl build coverage, bus reset and async transaction tests, iso queue tests on hardware/emulators, and compat layout tests.
