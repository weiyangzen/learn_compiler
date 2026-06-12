# Research: sources/linux/block/bsg.c

## Purpose
`bsg.c` is the block layer’s character-device implementation for the SG v4 / BSG interface. It creates `/dev/bsg/*` nodes backed by request queues, handles ioctl and io_uring command entry points, and manages registration/lifetime of `struct bsg_device`.

## Important APIs/data structures
- `struct bsg_device`: per-device frontend state with:
  - `queue`
  - embedded `device` and `cdev`
  - tunables `max_queue`, `timeout`, `reserved_size`
  - callbacks `sg_io_fn` and `uring_cmd_fn`
- Queue registration API:
  - `bsg_register_queue()`
  - `bsg_unregister_queue()`
- File operations:
  - `bsg_open()`
  - `bsg_release()`
  - `bsg_ioctl()`
  - `bsg_uring_cmd()`
- Helpers:
  - `bsg_timeout()`
  - `bsg_sg_io()`
  - `bsg_get_command_q()`
  - `bsg_set_command_q()`
  - `bsg_check_uring_features()`
- Global registration state:
  - `bsg_minor_ida`
  - `bsg_class`
  - `bsg_major`

## Control flow
- Module/device init:
  - `bsg_init()` registers the `bsg` device class, allocates a char-device major for up to `BSG_MAX_DEVS`, and runs as a `device_initcall`.
- Queue registration:
  - `bsg_register_queue()` allocates a `bsg_device`, reserves a minor from the IDA, initializes the device object and cdev, adds the character device, and creates a `bsg` symlink under the disk queue kobject when available.
  - `bsg_unregister_queue()` removes the symlink, deletes the cdev/device, and drops the final device reference.
- Open/close:
  - `bsg_open()` takes a queue reference with `blk_get_queue()`.
  - `bsg_release()` drops it.
- SG ioctl path:
  - `bsg_ioctl()` handles BSG-specific queue-depth ioctls, legacy SG/SCSI compatibility ioctls, timeout and reserved-size tuning, and `SG_IO`.
  - `SG_IO` routes through `bsg_sg_io()`, which copies in `sg_io_v4`, validates the guard byte, calls the per-device `sg_io_fn`, and copies the updated header back out.
- io_uring path:
  - `bsg_uring_cmd()` validates that the ring supports 128-byte SQEs and 32-byte CQEs, requires a device `uring_cmd_fn`, and delegates the request.
- Device release:
  - `bsg_device_release()` frees the minor and deallocates `bsg_device` when the embedded device refcount reaches zero.

## Dependencies
- Character-device core (`cdev`, class/device registration, IDA).
- Request queue lifetime helpers `blk_get_queue()` / `blk_put_queue()`.
- SG and SCSI ioctl definitions.
- io_uring command support.
- Queue capability queries like `queue_max_bytes()`.

## Integration points
- Used by `bsg-lib.c` and potentially other queue providers through `bsg_register_queue()` / `bsg_unregister_queue()`.
- Exposes a userspace ABI through `/dev/bsg/*`, `SG_IO`, several SG compatibility ioctls, and optional io_uring passthrough.
- Connects queue sysfs/kobject hierarchy to the character device through a `bsg` symlink under the disk queue object.

## Risks
- The file preserves SG compatibility behavior, including odd legacy semantics such as fixed version responses and limited ioctl emulation. Changes here risk userspace regressions.
- Queue lifetime is tied to open file descriptors through `blk_get_queue()`. Missing references would produce use-after-free, while leaked references would block queue teardown.
- `bsg_check_uring_features()` hard-requires big SQE/CQE support; partial io_uring implementations will fail with `-EOPNOTSUPP`.
- Timeout and reserved-size tuning are per-device mutable state and can affect request behavior across all file users.

## Test/build signals
- Exported symbols:
  - `bsg_register_queue`
  - `bsg_unregister_queue`
- `device_initcall(bsg_init)` is the main initialization signal.
- Visible runtime artifacts:
  - `/dev/bsg/<name>`
  - queue symlink `.../queue/bsg`
  - ioctl success/failure behavior for SG_GET/SET_* and SG_IO
- Warning signal: unsupported `SCSI_IOCTL_SEND_COMMAND` logs a ratelimited warning and returns `-EINVAL`.
