# Research: sources/linux/drivers/most/most_cdev.c

## Purpose

`most_cdev.c` implements the MOST character-device component. It registers a MOST component named `cdev`, creates `/dev` character devices for linked MOST channels, and maps user `read`, `write`, `poll`, `open`, and `close` operations onto MOST core channel and MBO APIs.

## Important APIs/Data Structures

- `struct cdev_component comp` stores the character-device major/minor allocation state, minor IDA, and embedded `struct most_component`.
- `struct comp_channel` represents one cdev-backed MOST channel. It owns waitqueue, unlink spinlock, `struct cdev`, device pointer, IO mutex, interface/channel/config references, device number, partial-buffer offset, FIFO of `struct mbo *`, open reference flag, and list node.
- `channel_fops` implements `.open`, `.release`, `.read`, `.write`, and `.poll`.
- Component callbacks are `comp_probe()`, `comp_disconnect_channel()`, `comp_rx_completion()`, and `comp_tx_completion()`.

## Control Flow

- Module init registers class `most_cdev`, initializes minor IDA, allocates a character-device region, registers the MOST component, and registers the component's configfs subsystem.
- Configfs/core link creation calls `comp_probe()`, which allocates a minor, creates `comp_channel`, initializes and adds the `cdev`, allocates a FIFO sized by `cfg->num_buffers`, adds the channel to `channel_list`, creates the device node, and emits a uevent.
- `comp_open()` validates file access mode against channel direction, rejects removed or already-open devices, starts the MOST channel with `most_start_channel()`, and marks it opened.
- `comp_write()` waits for or obtains an MBO from the MOST core, copies user data into it, and submits it when the buffer is full or the datatype is control/async.
- `comp_read()` waits for an RX-completed MBO in the local FIFO, copies data to userspace, and returns the MBO to the core when fully consumed.
- `comp_poll()` reports readable or writable readiness based on direction, device lifetime, local FIFO state, and core MBO availability.
- RX completion from the core queues MBOs into the local FIFO and wakes readers. TX completion wakes writers.
- Disconnect marks the device gone, destroys the cdev/device node, stops the channel if open, wakes waiters, and frees channel memory when no user still holds it.
- Module exit deregisters configfs and the component, destroys remaining cdevs/channels, releases the char-device region, destroys IDA, and unregisters the class.

## Dependencies

- Kernel char-device, class/device, cdev, file operation, kfifo, waitqueue, poll, usercopy, IDA, list, spinlock, mutex, and module APIs.
- MOST core APIs from `<linux/most.h>` for component registration, configfs subsystem registration, channel start/stop, MBO get/put/submit, and MBO availability.
- Depends on configfs/core link setup to provide valid channel configuration, especially direction, datatype, buffer size, and number of buffers.

## Integration Points

- Registers as MOST component `cdev`, so configfs links under `most_cdev` default to this component.
- Creates user-visible character devices in class `most_cdev`.
- Uses MOST core MBO operations to bridge userspace bytes to HDM buffers.
- Receives core RX/TX completion callbacks after `most_start_channel()` arms the channel.

## Risks

- Only one opener is allowed per channel through `access_ref`; concurrent open/close and disconnect are protected by `io_mutex` plus `unlink` spinlock.
- Partial TX writes are accumulated in one MBO; close/disconnect must flush or return any queued MBOs through `stop_channel()`.
- Usercopy errors can leave a partially filled TX MBO queued in the local FIFO until later writes or close.
- RX path returns zero copied bytes if `copy_to_user()` fails after wait; callers may interpret that differently from an explicit fault.
- Disconnect while a process is blocked in read/write/poll relies on `c->dev = NULL` and waitqueue wakeups to break out safely.

## Test/Build Signals

- Build coverage should enable `CONFIG_MOST_CDEV` with `CONFIG_MOST`.
- Runtime tests should create a configfs cdev link, verify `/dev` node creation, enforce read-only for RX and write-only for TX, reject double open with `-EBUSY`, and exercise blocking/nonblocking read/write/poll.
- Teardown tests should unlink or deregister the interface while the cdev is open and while readers/writers are blocked.
- Data tests should cover partial writes, full-buffer writes, control/async immediate submit, RX FIFO delivery, TX completion wakeups, and module unload cleanup.
