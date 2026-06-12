# Research: sources/linux/drivers/gpio/gpio-ljca.c

## Purpose
This auxiliary-bus driver exposes Intel La Jolla Cove Adapter USB GPIO pins. It communicates with LJCA firmware over command packets, supports direction/value/pinconf operations, and handles asynchronous GPIO interrupt events.

## Important APIs/Data Structures
`struct ljca_gpio_dev` stores the LJCA client, gpiochip, GPIO info, valid/output/IRQ bitmaps, per-pin connect modes, IRQ and transfer mutexes, work item, and command buffers. Packet structures `ljca_gpio_op` and `ljca_gpio_packet` describe command payloads. Key functions include config/read/write transfer helpers, GPIO callbacks, IRQ set_type/mask/unmask/bus-sync callbacks, event callback, and async re-enable work.

## Control Flow
Probe allocates state from auxiliary device platform data, initializes mutexes, fills gpiochip callbacks and valid-mask logic, registers the LJCA event callback, configures a simple threaded gpio IRQ chip, initializes deferred work, and registers the gpiochip. IRQ events arrive through `ljca_gpio_event_cb`, dispatch child IRQs, mark lines for re-enable, and schedule work to unmask hardware interrupts if still logically unmasked.

## Dependencies
It depends on `linux/usb/ljca.h`, auxiliary bus, ACPI naming, gpiolib, irqchip helpers, mutexes, workqueues, and LJCA transfer/event APIs.

## Integration Points
The auxiliary ID is `usb_ljca.ljca-gpio`. It imports the `LJCA` namespace and uses `struct ljca_gpio_info` valid-pin data supplied by the parent LJCA layer. Pin configuration maps pull-up/down and interrupt modes into LJCA firmware connect-mode bits.

## Risks
Command buffers are shared and protected by `trans_lock`; any missed locking would corrupt packet transfers. Interrupt state uses several bitmaps (`unmasked`, `enabled`, `reenable`) and depends on bus-sync for hardware updates. Remove orders `gpiochip_remove`, event unregister, then work cancellation, so event/work races are an important review area.

## Test/Build Signals
Build signals are auxiliary driver registration and namespace import. Runtime tests should cover valid-mask filtering, direction changes, pinconf pull modes, all IRQ trigger types, event callback dispatch, deferred re-enable behavior, read packet validation, and cleanup on gpiochip registration failure.
