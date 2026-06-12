# Research: sources/linux/drivers/gpio/gpiolib-cdev.c

## Purpose
This file implements the GPIO userspace character-device ABI for `/dev/gpiochipN`. It handles chip information, line information watches, v2 line requests, event delivery, debounce, optional hardware timestamping, and v1 compatibility interfaces when enabled.

## Important APIs/Data Structures
`struct gpio_chardev_data` is per-open chip state with watched-line bitmap, line-info event FIFO, wait queue, notifiers, and file reference. `struct linereq` represents a v2 line request, holding requested `struct line` entries, event FIFO, sequence counter, configuration mutex, and unregister notifier. `struct line` tracks one requested descriptor, IRQ, edge flags, debounce work, timestamps, sequence numbers, and optional HTE state. V1-only structures include `struct linehandle_state` and `struct lineevent_state`.

The exported registration API is `gpiolib_cdev_register()` and `gpiolib_cdev_unregister()`. User-facing operations are implemented through file operations for the chip fd, v2 line fd, v1 linehandle fd, and v1 lineevent fd.

## Control Flow
Chip registration initializes a `cdev`, assigns `gdev->dev.devt`, allocates an ordered line-state workqueue, and calls `cdev_device_add()`. Opening `/dev/gpiochipN` allocates `gpio_chardev_data`, a watched-line bitmap, and registers line-state and device-unregister notifiers.

`gpio_ioctl()` dispatches chip info, line info, watch/unwatch, v2 line request creation, and optional v1 request creation. `linereq_create()` validates the v2 request and config, allocates flexible line state, requests each descriptor, applies flags and direction, installs edge detection if requested, registers an unregister notifier, and returns an anonymous inode fd. Subsequent line fd ioctls read/set values or reconfigure lines. Event reads and polls use a KFIFO protected by the waitqueue spinlock.

Edge events are produced either by threaded IRQ handlers, software debounce delayed work, or HTE callbacks. Line-info changes are reported through a raw notifier path that snapshots descriptor state in atomic context, defers sleeping pinctrl checks to the per-device workqueue, and enqueues `gpio_v2_line_info_changed` events.

## Dependencies
This file depends on GPIO descriptor internals, cdev/anon-inode/file-descriptor helpers, uapi structs from `uapi/linux/gpio.h`, IRQ APIs, `kfifo`, wait queues, SRCU protection for chip lifetime, pinctrl line-availability checks, optional `CONFIG_HTE`, optional `CONFIG_GPIO_CDEV_V1`, and optional compat ioctl handling.

## Integration Points
It is the primary userspace ABI for GPIO chips and integrates with gpiolib registration through `gpiolib_cdev_register()`. It emits line-state notifications consumed by watchers, reacts to GPIO device unregister notifications, and maps descriptor flags to stable uapi flags. Userspace tools such as libgpiod exercise this path.

## Risks
The file has a large concurrency surface: chip unregister, line reconfiguration, IRQ callbacks, debounce work, HTE callbacks, blocking reads, and notifier work all interact. Correct SRCU guards, mutexes, spinlocks, and reference management are essential. ABI validation is strict because padding, mixed v1/v2 watches, unsupported flags, and invalid masks must return stable errors. The source snapshot shows duplicated or malformed statements in several sections, including v1 handle/event paths and edge handling, which are strong build-risk signals if this exact snapshot is compiled.

## Test/Build Signals
Builds should cover `CONFIG_GPIO_CDEV_V1`, `CONFIG_COMPAT`, `CONFIG_HTE`, and configurations without those options. Runtime tests should exercise chip info ioctls, v2 input/output line requests, sparse get/set masks, reconfiguration, edge events, debounce, line-info watch/unwatch, chip removal while fds are open, nonblocking reads, and v1 compatibility if enabled.
