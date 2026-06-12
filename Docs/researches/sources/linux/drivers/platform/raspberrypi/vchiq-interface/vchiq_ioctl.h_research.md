# Research: sources/linux/drivers/platform/raspberrypi/vchiq-interface/vchiq_ioctl.h

## Purpose
This header defines the ioctl ABI structures and command numbers used by the VCHIQ character device.

## Important APIs/Data Structures
- `VCHIQ_IOC_MAGIC` is the ioctl magic value `0xc4`.
- `struct vchiq_service_params` describes service fourcc, userspace callback pointer, userdata, and version range.
- `struct vchiq_create_service`, `vchiq_queue_message`, `vchiq_queue_bulk_transfer`, `vchiq_await_completion`, `vchiq_dequeue_message`, `vchiq_get_config`, `vchiq_set_service_option`, and `vchiq_dump_mem` are ioctl payloads.
- `VCHIQ_IOC_*` macros define commands from `CONNECT` through `CLOSE_DELIVERED`, with `VCHIQ_IOC_MAX` set to `17`.

## Control Flow
The header itself has no runtime control flow. `vchiq_dev.c` switches on these ioctl numbers and copies the associated structures to or from userspace according to `_IO`, `_IOW`, `_IOR`, and `_IOWR` direction metadata.

## Dependencies
It depends on Linux ioctl macros and the public `linux/raspberrypi/vchiq.h` definitions for `struct vchiq_header`, `struct vchiq_element`, `struct vchiq_config`, enum types, and bulk modes.

## Integration Points
The header is included by the VCHIQ character-device implementation and must stay in sync with userspace libraries using `/dev/vchiq`. Compat handling in `vchiq_dev.c` mirrors several of these structures for 32-bit callers.

## Risks
This file defines ABI layout, so field type or order changes can break userspace. Embedded userspace callback pointers are passed through but not called directly by the kernel; they are returned in completion metadata. `VCHIQ_INVALID_HANDLE` uses all bits set and must not conflict with valid service handles.

## Test/Build Signals
Build signals include successful inclusion by `vchiq_dev.c` and matching `ioctl_names` array size. Runtime ABI tests should validate all ioctl numbers, structure sizes on native and compat callers, and expected error returns for invalid handles or sizes.
