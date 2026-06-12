# Research: sources/linux/drivers/misc/mei/main.c

## Purpose
`main.c` implements the MEI character device class, file operations, user ioctl interface, poll/fsync/fasync behavior, sysfs attributes, minor allocation, device registration/deregistration, and module initialization/exit for the shared MEI core.

## Important APIs/Data Structures
Important file operations are `mei_open()`, `mei_release()`, `mei_read()`, `mei_write()`, `mei_ioctl()`, `mei_poll()`, `mei_fsync()`, and `mei_fasync()`, collected in `mei_fops`. Exported device APIs are `mei_register()`, `mei_deregister()`, and `mei_set_devstate()`. Global registration data includes `mei_class`, `mei_devt`, `mei_minor_lock`, and `mei_idr`. Sysfs attributes include `fw_status`, `hbm_ver`, `hbm_ver_drv`, `tx_queue_limit`, `fw_ver`, `dev_state`, `trc`, and `kind`.

## Control Flow
Open looks up a minor, gets the device, checks enabled state, and allocates a linked host client. Release removes any file-specific vtag, disconnects the client when the final vtag closes, flushes queues, unlinks, and frees the client. Read starts or reuses a read callback, waits unless nonblocking, copies completed data to user space, and frees the callback when fully consumed. Write validates state, connection, active firmware client, MTU, queue limit, allocates a callback, copies user data, attaches the file's vtag, and queues the write. Ioctl handles connect, connect-vtag, notify set, and notify get. Registration allocates a minor, cdev, device object, sysfs groups, and debugfs entry.

## Dependencies
The file depends on public `<linux/mei.h>`, `mei_dev.h`, and `client.h`. It calls client helpers, firmware status/TRC hooks, MEI bus init/exit, debugfs registration, runtime PM, cdev/class APIs, IDR minor allocation, and user-copy helpers.

## Integration Points
Physical MEI drivers call `mei_register()` and `mei_deregister()` after hardware initialization. User space interacts through `/dev/mei*`, ioctls, poll, read, write, fsync, and sysfs. `mei_set_devstate()` wakes lifecycle waiters and notifies the `dev_state` sysfs attribute.

## Risks
All user-facing paths depend on `device_lock` ordering and correct client state transitions. Vtag sharing can replace a newly opened client with an existing one, so release must distinguish final and non-final vtag users. Queue limit handling blocks writers and must wake correctly. Sysfs `fw_status` may resume the parent device and must release runtime PM references.

## Test/Build Signals
Build signals include module init/exit and exported registration symbols resolving. Runtime signals include `/dev/meiN` creation, sysfs attribute readability, successful connect ioctls, nonblocking read/write behavior, poll readiness, vtag connect behavior, and clean deregistration without leaked minors.
