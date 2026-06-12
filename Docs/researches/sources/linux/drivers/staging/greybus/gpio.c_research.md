# Research: sources/linux/drivers/staging/greybus/gpio.c

## Purpose
`gpio.c` bridges a Greybus GPIO protocol CPort to Linux `gpio_chip` and IRQ-chip interfaces. It exposes remote Greybus GPIO lines as local GPIOs, supports direction/value/debounce operations, and maps Greybus IRQ events into Linux IRQ handling.

## Important APIs/Data Structures
- `struct gb_gpio_line` caches per-line state: active, direction, value, debounce, IRQ type, mask state, and pending updates.
- `struct gb_gpio_controller` owns the gbphy device, Greybus connection, line array, `gpio_chip`, `irq_chip`, and IRQ mutex.
- Greybus operation helpers cover line count, activate/deactivate, direction, value, debounce, IRQ mask/unmask/type.
- GPIO callbacks: request/free, get/set direction, get/set value, set_config.
- IRQ callbacks: mask, unmask, set_type, bus_lock, bus_sync_unlock.

## Control Flow
Probe creates a Greybus connection for the gbphy CPort, enables TX, queries line count, allocates line state, initializes GPIO/IRQ descriptors, enables full RX/TX, registers the GPIO chip, then drops the gbphy runtime PM reference. GPIO request activates a remote line and free deactivates it. Value and direction callbacks issue synchronous Greybus operations. IRQ mask/type changes are staged in memory and flushed under `irq_bus_sync_unlock()`. Incoming `GB_GPIO_TYPE_IRQ_EVENT` requests validate the line and dispatch the mapped Linux IRQ with `generic_handle_irq_safe()`.

## Dependencies
- gbphy bus API from `gbphy.h`.
- Linux GPIO, IRQ domain, IRQ chip, mutex, and Greybus APIs.
- Greybus protocol structs/types from `<linux/greybus.h>`.

## Integration Points
- Binds through `gbphy_driver` to `GREYBUS_PROTOCOL_GPIO`.
- Registers a dynamic-base `gpio_chip` named `greybus_gpio`.
- Installs a nested-ish IRQ domain through `gpio_irq_chip` with events arriving from Greybus rather than a parent IRQ line.

## Risks
- `event->which > ggc->line_max` permits values equal to `line_max` but rejects only greater; this matches allocation of `line_max + 1` lines, but depends on `line_max` being a highest index, not count.
- IRQ operations report errors only through logs in low-level mask/unmask/type helpers.
- Runtime PM references are held while lines are active; mismatched request/free or failed deactivate can affect suspend behavior.
- Connection is enabled TX-only during setup to avoid receiving events before the GPIO chip is ready.

## Test/Build Signals
- Build requires GPIO and IRQ framework symbols plus gbphy exports.
- Runtime tests should cover line-count query, request/free PM pairing, direction/value operations, debounce config bounds, IRQ type conversion, unsolicited IRQ events, and disconnect while GPIOs are registered.
