# Research: sources/linux/drivers/gpio/gpio-dln2.c

## Purpose
GPIO and interrupt driver for the Diolan DLN-2 USB-GPIO adapter, using DLN-2 MFD command transfers and asynchronous event callbacks.

## Important APIs and Data Structures
`struct dln2_gpio` holds the platform device, gpiochip, cached direction bitmap, IRQ mask/enabled bitmaps, per-pin IRQ type, and `irq_lock`. Packed request/response structures represent DLN-2 command payloads. Commands cover pin enable/disable, direction, input/output value, debounce, and event configuration.

## Control Flow
Probe queries pin count, clamps to 32, initializes GPIO callbacks, configures a gpio irqchip with no parent IRQ, registers the gpiochip, and registers `dln2_gpio_event()` for condition-met events. GPIO request enables a pin and caches its direction. Direction-output writes the output value before changing direction. IRQ mask/unmask only update software bitmaps; bus-sync unlock compares desired and hardware-enabled states and sends event config commands. Events validate payload and pin, filter rising/falling edge events, and dispatch child IRQs.

## Dependencies
Depends on DLN-2 MFD transfer/event APIs, GPIO core, IRQ core, mutexes, and platform-device children created by the MFD.

## Integration Points
Platform alias is `dln2-gpio`. Interrupt integration is event-callback based, not a physical parent IRQ handled by this driver.

## Risks
Direction is cached to avoid transfers, so failed or external direction changes can desynchronize state. Debounce command takes only duration and is not per-pin in the payload here. Event configuration is deferred until IRQ bus unlock; errors are logged but not reported to the original mask/unmask caller.

## Test and Build Signals
Build requires `linux/mfd/dln2.h`. Runtime tests should cover pin count query, pin enable/disable, cached direction transitions, value reads for input and output pins, debounce config, IRQ event filtering, and event callback registration/removal.
