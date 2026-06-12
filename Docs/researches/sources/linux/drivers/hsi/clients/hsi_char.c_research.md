# Research: sources/linux/drivers/hsi/clients/hsi_char.c

## Purpose
This driver exposes HSI/SSI channels as character devices so userspace can read, write, configure, and send break frames over an HSI client port. It supports up to 16 logical channels per HSI client and manages HSI message pools per open channel.

## Important APIs/Data Structures
`struct hsc_channel` is the per-channel state container: channel number, open/read/write/wakeline flags, free/RX/TX message lists, wait queues, spinlock, and back-pointers to the HSI client and client data. `struct hsc_client_data` owns the `cdev`, port mutex, port flags, HSI port use count, client pointer, and channel array. The file operations are `hsc_read`, `hsc_write`, `hsc_ioctl`, `hsc_open`, and `hsc_release`. Module parameter `max_data_size` caps user transfer size and must be a power of two from 4 through 65536.

## Control Flow
Module init validates `max_data_size` and registers an `hsi_client_driver` named `hsi_char`. Probe allocates `hsc_client_data`, reserves a major/minor range based on HSI controller and port IDs, initializes 16 channels, and adds a character device range. Open serializes through the client mutex, marks the selected channel open, claims and sets up the HSI port when the first channel opens, increments `usecnt`, and allocates four reusable HSI messages for the channel. Read validates length and channel range, marks a read pending, submits an async HSI read, waits for completion on `rx_wait`, copies received data to userspace, and returns the message to the free list. Write mirrors this path with `copy_from_user()`, `hsi_async_write()`, `tx_wait`, and TX completion status. Release stops a held wake line, drops the shared HSI port claim when the last channel closes, frees queued messages, clears channel flags, and wakes waiters.

## Dependencies
The driver depends on the HSI core API (`hsi_alloc_msg`, `hsi_async_read`, `hsi_async_write`, `hsi_claim_port`, `hsi_release_port`, `hsi_setup`, `hsi_flush`), character device APIs, scatterlists, wait queues, spinlocks, mutexes, and UAPI definitions from `linux/hsi/hsi_char.h`.

## Integration Points
The `hsc_ioctl()` interface integrates userspace with HSI control operations: reset/flush, power management wake-line control, break send, RX config set/get, and TX config set/get. RX frame mode arms break reception through `hsc_break_request()`, and received HWBREAK is broadcast to all reading channels as zero-length completed reads. Minor numbers are derived from HSI ID, port ID, and channel, giving each client port a stable block of 16 character-device minors.

## Risks
Only one read and one write can be pending per channel; concurrent users receive `-EBUSY`. Interrupted waits flush the whole HSI client, which may affect other channels sharing the same port. `hsc_break_received()` broadcasts to all active readers and calls `hsi_flush()`, so break handling is intentionally disruptive. The major number is global while each HSI client registers a minor range; collisions depend on the bit masks in `HSC_BASEMINOR()`.

## Test/Build Signals
Build is controlled by `CONFIG_HSI_CHAR` and should produce `hsi_char.o` or `hsi_char.ko`. Runtime load should log `HSI/SSI char device loaded`. Functional signals are successful character device registration, `open()` claiming the HSI port once across channels, aligned reads/writes completing through async HSI callbacks, ioctl config changes surviving `hsi_setup()`, and break send/receive paths returning expected zero-length reads or errors.
