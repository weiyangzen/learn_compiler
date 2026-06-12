# Research: sources/linux/drivers/i2c/i2c-dev.c

## Purpose

This file implements the `/dev/i2c-*` character-device interface. It mirrors registered I2C adapters as character devices, creates anonymous per-file clients for userspace addressing, and exposes raw I2C and SMBus transactions through read/write and ioctl operations.

## Important APIs/Data Structures

- `struct i2c_dev` links an adapter to a `struct device`, `struct cdev`, and global list entry.
- `i2cdev_fops` exposes `.read`, `.write`, `.unlocked_ioctl`, `.compat_ioctl`, `.open`, and `.release`.
- `i2cdev_ioctl` handles `I2C_SLAVE`, `I2C_SLAVE_FORCE`, `I2C_TENBIT`, `I2C_PEC`, `I2C_FUNCS`, `I2C_RDWR`, `I2C_SMBUS`, `I2C_RETRIES`, and `I2C_TIMEOUT`.
- `i2cdev_ioctl_rdwr` copies user `struct i2c_msg` arrays, validates message lengths, handles `I2C_M_RECV_LEN`, marks buffers DMA-safe, calls `i2c_transfer`, and copies read data back.
- `i2cdev_ioctl_smbus` validates SMBus ioctl parameters and calls `i2c_smbus_xfer`.
- Compat structures translate 32-bit userspace ioctl layouts.

## Control Flow

- Module init reserves the I2C major/minor range, registers the `i2c-dev` class, subscribes to I2C bus notifications, and attaches devices for adapters already present.
- On adapter add notifications, `i2cdev_attach_adapter` allocates an `i2c_dev`, initializes a cdev and device named `i2c-N`, and publishes it under the adapter.
- Opening `/dev/i2c-N` obtains the adapter, allocates an anonymous unregistered `i2c_client`, and stores it in `file->private_data`.
- Read/write require I2C-level functionality, clamp transfers to 8192 bytes, and use `i2c_master_recv` or `i2c_master_send` against the anonymous client's selected address.
- Address-setting ioctls validate range and, unless forced, reject addresses already bound to active drivers across the relevant mux tree.
- Module exit unregisters the notifier, detaches character devices, unregisters the class, and releases the chrdev region.

## Dependencies

- I2C core adapter lookup, transfer, SMBus, functionality, and bus-notifier APIs.
- Character-device, device-class, file-operation, and user-copy kernel APIs.
- Compat syscall support under `CONFIG_COMPAT`.
- Mux topology helpers through adapter parent/child checks and `i2c_adapter_type`.

## Integration Points

- Userspace tools such as `i2cdetect`, `i2cget`, `i2cset`, and custom programs interact with adapters through this file's ABI.
- The I2C core notifies this module of adapter additions/removals through `i2c_bus_type` bus notifications.
- Raw `I2C_RDWR` messages bypass the anonymous client's address and operate directly on the adapter.
- SMBus ioctl traffic reuses core SMBus transfer and emulation logic.

## Risks

- `I2C_SLAVE_FORCE` can talk to an address with a kernel driver bound, so userspace can corrupt device state.
- The anonymous client is not registered with the driver model; code must not expect it in normal client lists.
- Large transfers are clamped or rejected at 8192 bytes, and `I2C_RDWR` has a maximum message count.
- `I2C_M_RECV_LEN` requires careful buffer sizing from userspace or returns `-EINVAL`.
- Adapter retry and timeout ioctls mutate adapter-wide settings, affecting kernel clients too.

## Test/Build Signals

- Build signal: module compiles with and without `CONFIG_COMPAT`.
- Runtime signal: `/dev/i2c-N` devices appear and disappear as adapters are registered and removed, with `name` sysfs attributes matching adapter names.
- ABI signal: `I2C_FUNCS`, `I2C_RDWR`, `I2C_SMBUS`, read, and write operations return expected transfer counts or errno.
- Negative signal: missing adapter returns `-ENODEV`, unsupported functionality returns `-EOPNOTSUPP`, and busy address selection returns `-EBUSY`.
