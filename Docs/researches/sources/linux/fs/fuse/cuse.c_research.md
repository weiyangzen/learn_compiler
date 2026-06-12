# Research: sources/linux/fs/fuse/cuse.c

## Purpose
`cuse.c` implements CUSE, character devices in userspace. It creates `/dev/cuse`, negotiates a CUSE initialization request with a userspace daemon, registers a character device, and routes frontend character-device operations through FUSE request machinery.

## Important APIs and Data Structures
`struct cuse_conn` embeds `struct fuse_conn` and a dummy `struct fuse_mount`, plus registered `cdev`, `device`, list linkage, and `unrestricted_ioctl`. Frontend file operations include read/write iterators, open/release, ioctl, compat ioctl, poll, and llseek. Channel operations override the base `fuse_dev_operations` for `/dev/cuse` open and release.

## Control Flow
Opening `/dev/cuse` allocates a `cuse_conn`, initializes its embedded FUSE connection, installs a FUSE device, marks the connection initialized, and sends a background `CUSE_INIT` request. The init reply is processed by `cuse_process_init_reply()`, which validates protocol version, records negotiated limits, parses packed `DEVNAME`, reserves a device number, creates a `struct device`, registers a `cdev`, and publishes the connection in `cuse_conntbl`. Frontend opens find the matching connection by devt, take a connection reference, and call `fuse_do_open()`. Closing the channel removes the connection from the table, unregisters the device and cdev, and releases the FUSE device.

## Dependencies
The file depends on FUSE request/device internals, miscdevice registration, Linux char device APIs, class/device sysfs APIs, user namespaces, kobject uevents, and direct I/O/ioctl helpers from FUSE file code.

## Integration Points
The `/dev/cuse` channel reuses `fuse_dev_operations` for daemon communication. The published character device forwards reads, writes, ioctls, and polls to FUSE helpers. Sysfs attributes mirror fusectl-style `waiting` and `abort`.

## Risks
Initialization spans asynchronous daemon reply handling and device registration, so cleanup paths must unwind devt, device, cdev, folio, and argument allocations correctly. Device names must be unique. The connection table is protected by `cuse_lock`; missing reference management could race device open with channel teardown.

## Test/Build Signals
Signals include CUSE module init, `/dev/cuse` creation, successful CUSE_INIT negotiation, character-device creation/removal uevents, frontend read/write/ioctl routing, and failure tests for malformed `DEVNAME`, version mismatch, and duplicate names.
