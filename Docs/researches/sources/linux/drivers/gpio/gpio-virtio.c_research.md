# Research: sources/linux/drivers/gpio/gpio-virtio.c

## Purpose

This file implements a gpiolib driver for virtio GPIO devices. It translates GPIO direction, value, line naming, and optional IRQ operations into virtqueue request and event messages defined by the virtio GPIO uapi. The device is virtual and transport-neutral from the GPIO user's perspective, but every operation is serialized through virtio request buffers and completion callbacks.

## Important APIs/Data Structures

`struct virtio_gpio` owns the `struct virtio_device`, `struct gpio_chip`, request virtqueue, optional event virtqueue, per-line request storage, and IRQ synchronization. `struct virtio_gpio_line` contains one request/response pair, a mutex, completion, and returned length. `struct vgpio_irq_line` tracks IRQ type, disabled/masked/queued state, and one pending event request/response. Key APIs are `_virtio_gpio_req`, `virtio_gpio_req`, the gpio callbacks, `virtio_gpio_irq_prepare`, irq chip callbacks, `virtio_gpio_request_vq`, `virtio_gpio_event_vq`, and `virtio_gpio_probe`.

## Control Flow

Probe reads `ngpio` and `gpio_names_size` from virtio config space, allocates line state, initializes the gpio chip, optionally sets up IRQ state if `VIRTIO_GPIO_F_IRQ` is present, finds virtqueues, marks the device ready, retrieves line names, and calls `gpiochip_add_data`. A GPIO request locks the line buffer, fills a request scatterlist and response scatterlist, serializes virtqueue access with `vgpio->lock`, kicks the queue, waits for completion, then validates status and returned length. IRQ enable/type/mask changes are staged under irq bus lock and committed by sending `VIRTIO_GPIO_MSG_IRQ_TYPE`; event buffers are queued on unmask and returned events are dispatched with `generic_handle_domain_irq`.

## Dependencies

The file depends on virtio core APIs, virtqueue scatterlists, Linux completion and mutex primitives, raw spinlocks for event queue state, gpiolib, generic irq domains, and `uapi/linux/virtio_gpio.h` plus `uapi/linux/virtio_ids.h` for protocol constants.

## Integration Points

It registers a `struct virtio_driver` for `VIRTIO_ID_GPIO` via `module_virtio_driver`. Gpiolib consumers access normal sleepable GPIO callbacks. Optional interrupt support integrates through `gc.irq` with no parent interrupt controller because events arrive from the virtqueue callback. Line names are fetched from the device using `VIRTIO_GPIO_MSG_GET_NAMES`.

## Risks

Request operations can block indefinitely if a virtio device never completes a queued buffer. IRQ state spans mutex-protected and raw-spinlock-protected regions, so changes to queueing rules must preserve the current lock ordering. Name parsing trusts the configured size after forcing the last byte to NUL, but malformed name blocks can still drop all names. Remove order matters: the gpiochip is removed before virtqueues are reset and deleted.

## Test/Build Signals

Build and binding signals are `MODULE_DEVICE_TABLE(virtio, id_table)`, the feature table containing `VIRTIO_GPIO_F_IRQ`, `module_virtio_driver`, and `MODULE_DESCRIPTION("VirtIO GPIO driver")`. Runtime validation should cover zero-`ngpio` rejection, basic get/set/direction requests, optional IRQ event delivery, malformed response status or length handling, and line-name block bounds checking.
