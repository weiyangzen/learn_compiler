# Research: sources/linux/include/uapi/linux/virtio_gpio.h

## Purpose

`virtio_gpio.h` defines the virtio GPIO device ABI. It describes feature bits, request and response message types, direction/value operations, GPIO name retrieval, and optional interrupt request/response payloads.

## Important APIs/Data Structures

- Feature bit: `VIRTIO_GPIO_F_IRQ` for interrupt support.
- Message types: get names, get/set direction, get/set value, and IRQ type.
- Status values: `VIRTIO_GPIO_STATUS_OK` and `ERR`.
- Direction values: none, output, and input.
- IRQ type values: none, rising, falling, both, level high, and level low.
- `struct virtio_gpio_config` reports GPIO count and name-table size.
- `struct virtio_gpio_request` and `virtio_gpio_response` carry command, GPIO number, value, status, and returned value.
- `struct virtio_gpio_response_get_names` returns variable-length GPIO names.
- `struct virtio_gpio_irq_request` and `virtio_gpio_irq_response` support IRQ event delivery and validation.

## Control Flow

The driver reads config to learn `ngpio` and name buffer size, then sends request messages to query names, directions, values, or configure direction/value/IRQ type. Responses return a status and optional value. If IRQ support is negotiated, IRQ request/response messages report which GPIO interrupt is valid.

## Dependencies

The header includes `<linux/types.h>` and uses little-endian integer fields for virtio message payloads.

## Integration Points

- Used by virtio GPIO guest drivers and device emulators.
- Integrates with kernel GPIO line abstractions by mapping virtio GPIO numbers to line names, directions, values, and IRQ triggers.
- IRQ feature negotiation gates use of the IRQ queue or IRQ message path.

## Risks

GPIO indexes must be validated against `ngpio`. `gpio_names_size` and the flexible names response require bounded parsing. IRQ type constants include both edge and level modes; unsupported modes should produce error status. Endianness must be honored for request fields.

## Test/Build Signals

Build checks should compile the header and verify struct layout. Runtime tests should read config, retrieve names, get/set directions and values, reject invalid GPIO numbers, negotiate IRQ support, configure all IRQ types, and validate IRQ response status values.
