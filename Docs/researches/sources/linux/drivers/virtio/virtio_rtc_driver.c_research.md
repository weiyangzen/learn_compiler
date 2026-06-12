# Research: sources/linux/drivers/virtio/virtio_rtc_driver.c

## Purpose
This file is the virtio RTC core driver. It probes `VIRTIO_ID_CLOCK` devices, manages request and alarm virtqueues, implements typed virtio RTC request/response wrappers, discovers device clocks, and exposes clocks through the RTC class and/or PTP subsystems.

## Important APIs/data structures
`struct viortc_dev` stores the virtio device, optional RTC class wrapper, request/alarm queue wrappers, PTP clocks to unregister, alarm queue buffers, and clock count. `struct viortc_vq` wraps a `struct virtqueue` with a spinlock. `struct viortc_msg` owns one request buffer, one response buffer, a completion, reference count, and size metadata.

Exported internal APIs include `viortc_read()`, `viortc_read_cross()`, `viortc_cross_cap()`, `viortc_read_alarm()`, `viortc_set_alarm()`, `viortc_set_alarm_enabled()`, and `viortc_class_from_dev()`. Macro helpers declare typed messages and convert fields through virtio endian helpers.

## Control flow
Probe allocates `viortc_dev`, initializes virtqueues, marks the virtio device ready, discovers clocks, and if alarm support is negotiated, pre-populates the alarm queue with device-writable buffers and kicks it. Request operations allocate a `viortc_msg`, fill request fields, call `viortc_msg_xfer()`, validate response header/status/size, extract response fields, and release the message reference. `viortc_msg_xfer()` serializes queue access, adds one out and one in scatterlist, kicks if needed, waits for completion, and handles timeout/interruption.

Virtqueue callbacks share `viortc_do_cb()`, which disables callbacks while draining used buffers and re-enables them race-safely. Request queue completions store response length and complete the waiter. Alarm queue completions validate notification type/length, forward alarms to the RTC class wrapper, re-add the notification buffer, and notify the device if needed.

Clock initialization sends `CFG` to get clock count, queries each clock's capabilities, registers a UTC-like RTC class device when possible, and registers PTP clocks when configured. Removal unregisters PTP clocks, stops RTC class operations, resets the virtio device, and deletes queues. Restore recreates queues and re-populates alarm buffers.

## Dependencies
The file depends on virtio core/config APIs, `virtio_ids.h`, `uapi/linux/virtio_rtc.h`, completions, PM sleep callbacks, RTC class support through `virtio_rtc_class.c`, and PTP support through `virtio_rtc_ptp.c`.

## Integration points
It registers `virtio_rtc_drv` with `module_virtio_driver()`. The request wrappers are consumed by RTC class and PTP files. The alarm path integrates the virtio notification queue with RTC wake/interrupt semantics. The virtio feature table advertises `VIRTIO_RTC_F_ALARM` only when RTC class support is compiled in.

## Risks
Request message lifetime depends on the two-reference scheme: one reference for the waiter and one for the callback. Late completions after timeout rely on callback release or device removal. Alarm queue buffers must be re-fed reliably or alarm notifications can be lost. The sampled file contains an apparent duplicated/unreachable `return ret;` in `viortc_init_clock()` inside the PTP branch, which would prevent the `ret > 0` PTP exposure flag update from executing in that branch. Restore assumes the alarm queue index is valid after `viortc_init_vqs()` when alarms are supported.

## Test/build signals
Build with `CONFIG_VIRTIO_RTC_CLASS` and `CONFIG_VIRTIO_RTC_PTP` combinations to cover stubs and real integrations. Runtime signals include successful virtio probe for `VIRTIO_ID_CLOCK`, `CFG` reporting at least one clock, RTC/PHC device registration when capabilities permit, successful read/cross/alarm requests, alarm notification handling, suspend/resume restore without lost queue buffers, and no `xfer returned` debug errors or notification length/type warnings.
