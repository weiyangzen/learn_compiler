# Research: sources/linux/drivers/rpmsg/rpmsg_ctrl.c

## Purpose
This file implements the rpmsg control character device. It exposes `/dev/rpmsg_ctrlN` nodes used by userspace to create endpoint character devices or request backend channel creation and release through ioctl commands.

## Important APIs and data structures
The key structure is `struct rpmsg_ctrldev`, containing the backing rpmsg device, cdev, device object, and `ctrl_lock`. The file operations are open, release, and ioctl. Supported ioctls are `RPMSG_CREATE_EPT_IOCTL`, `RPMSG_CREATE_DEV_IOCTL`, and `RPMSG_RELEASE_DEV_IOCTL`.

## Control flow
Probe allocates a control device for an rpmsg device, initializes the cdev and device under `rpmsg_class`, allocates minor and ID values, registers the cdev, and stores drvdata on the parent rpmsg device. Open takes a device reference. Ioctl copies `struct rpmsg_endpoint_info` from userspace, translates it to `struct rpmsg_channel_info`, serializes under `ctrl_lock`, then creates an endpoint char device, creates an rpmsg channel, or releases a channel. Remove destroys all child endpoints, deletes the cdev, and drops the device reference.

## Dependencies
The implementation depends on rpmsg core APIs, `rpmsg_char.h`, Linux cdev and device APIs, IDA allocation, mutexes, and UAPI definitions from `<uapi/linux/rpmsg.h>`.

## Integration points
Transports create a control rpmsg device by calling `rpmsg_ctrldev_register_device()` from `rpmsg_internal.h`; virtio rpmsg and Qualcomm SMD use this path. Endpoint creation delegates to `rpmsg_chrdev_eptdev_create()`, while channel lifecycle delegates to `rpmsg_create_channel()` and `rpmsg_release_channel()`.

## Risks
Every ioctl copies endpoint info before checking the command, so invalid commands still require a readable argument pointer. Backend channel create/release operations are optional; unsupported transports return errors through the core wrappers. Remove holds `ctrl_lock` while destroying children, so child destruction must avoid re-entering the same lock in a conflicting way.

## Test and build signals
Build requires rpmsg core and char endpoint support for endpoint creation to succeed. Runtime signals include `/dev/rpmsg_ctrlN` nodes, successful `RPMSG_CREATE_EPT_IOCTL` producing `/dev/rpmsgN`, and meaningful errors for unsupported create/release channel operations.
