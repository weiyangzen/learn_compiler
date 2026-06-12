# Research: sources/linux/drivers/gpio/gpio-cs5535.c

## Purpose
AMD CS5535/CS5536 GPIO driver for 32 GPIOs, including exported helper functions for chip-specific GPIO event, IRQ routing, and register access features beyond the generic GPIO API.

## Important APIs and Data Structures
`struct cs5535_gpio_chip` holds the gpiochip, I/O base, platform device, and spinlock. Exported APIs include `cs5535_gpio_set()`, `cs5535_gpio_clear()`, `cs5535_gpio_isset()`, `cs5535_gpio_set_irq()`, and `cs5535_gpio_setup_event()`. Module parameter `mask` limits available pins.

## Control Flow
Probe allocates state, reads the I/O resource, requests the port region, initializes callbacks, sanitizes the pin mask to exclude reserved pins and the power button, and registers the gpiochip. GPIO request verifies the mask and disables auxiliary functions on the pin. Direction operations set input/output enable registers under lock. Set/clear helpers handle low and high banks differently, including an errata workaround for high-bank writes.

## Dependencies
Depends on platform I/O resources, x86 I/O port access, CS5535 register definitions, MSR access for IRQ selection, GPIO core, and spinlocks.

## Integration Points
Platform alias is `cs5535-gpio`. Other kernel code can use the exported CS5535 helper symbols for non-standard GPIO/event functionality.

## Risks
Global module parameter `mask` is modified during probe. The driver has chip errata-sensitive high-bank write behavior. Some pins are hardware-reserved and must remain masked. Exported helpers operate on the singleton-style driver state, so multiple-device assumptions would be unsafe.

## Test and Build Signals
Build requires CS5535 headers and architecture MSR support. Runtime tests should check port reservation, mask enforcement, direction/set/get, high-bank errata write paths, and exported event/IRQ helper behavior where hardware permits.
