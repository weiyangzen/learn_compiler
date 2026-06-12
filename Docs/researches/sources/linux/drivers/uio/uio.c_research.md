# Research: sources/linux/drivers/uio/uio.c

## Purpose
This file is the UIO core. It registers the `/dev/uioX` character device class, manages UIO device minors and sysfs attributes, exposes interrupt events to userspace, supports mmap of registered memory regions, and provides registration APIs for UIO drivers.

## Important APIs and Data Structures
Exported APIs are `uio_event_notify()`, `__uio_register_device()`, `__devm_uio_register_device()`, and `uio_unregister_device()`. Internal structures include `struct uio_map`, `struct uio_portio`, and `struct uio_listener`. Global state includes `uio_idr`, `minor_lock`, `uio_class`, `uio_major`, and `uio_cdev`. The file operations are `uio_open`, `uio_release`, `uio_read`, `uio_write`, `uio_mmap`, `uio_poll`, and `uio_fasync`.

## Control Flow
Module init allocates a character-device range, registers a cdev and class, and makes UIO registration possible. A leaf driver calls a UIO registration API with `struct uio_info`; the core allocates a minor, creates `uioX`, builds sysfs `maps` and `portio` children, and requests threaded IRQ handling when applicable. Interrupts call the device handler first, then the threaded core increments the event counter and wakes userspace. Open creates a listener snapshot; read blocks until the event counter changes; write delegates IRQ enable/disable to `irqcontrol`; mmap maps the selected memory region by page offset.

## Dependencies
The file depends on char devices, class/device core, IDR, kobjects/sysfs, wait queues, fasync, poll, IRQ APIs, mm/vm fault handling, DMA coherent mmap, and `linux/uio_driver.h`.

## Integration Points
Every UIO leaf driver in this subset registers through this core and exposes its resources in the sysfs layout created here. Userspace consumes `/dev/uioX`, `event`, `name`, `version`, `maps/mapN`, and optional `portio/portN` files.

## Risks
Memory mapping trusts driver-provided `struct uio_mem` fields; bad addresses, sizes, offsets, or memtypes can expose wrong memory. IRQ registration deliberately avoids devm because UIO devices can outlive parent teardown through open file descriptors. `info_lock` protects unregister races, but drivers must stop hardware interrupts before unregistering where needed.

## Test and Build Signals
Build requires `CONFIG_UIO`. Runtime signals include `/dev/uioX` creation, correct sysfs map metadata, blocking and nonblocking read behavior, poll/fasync notification on interrupts or `uio_event_notify()`, IRQ control writes reaching drivers, valid mmap for each memtype, and clean unregister with open file descriptors.
