# Research: sources/linux/drivers/gpio/gpio-siox.c

## Purpose
`gpio-siox.c` exposes SIOX process data as a 20-line GPIO controller. The first 12 lines are inputs sampled from incoming SIOX data, and the last 8 lines are outputs staged into outgoing SIOX data.

## Important APIs/data structures
`struct gpio_siox_ddata` stores the gpiochip, a mutex-protected output byte and input byte cache, plus IRQ state protected by a raw spinlock: enable mask, status mask, and per-input-line trigger types. `gpio_siox_driver` is a SIOX bus driver with `set_data` and `get_data` callbacks.

## Control flow
Probe allocates state, initializes locks, fills a sleepable 20-line gpiochip, configures a threaded nested IRQ chip, and registers it. `set_data` copies the staged output byte into the SIOX transmit buffer. `get_data` compares incoming input bits with the previous cache, updates IRQ status according to level and edge trigger masks, copies new input data, and calls `handle_nested_irq()` for each enabled triggered line. GPIO get returns cached input state for offsets 0-11 and staged output state for offsets 12-19. Direction callbacks enforce fixed input and output ranges.

## Dependencies
The file depends on the SIOX bus, gpiolib, nested/threaded IRQ handling, mutexes, raw spinlocks, and device-managed allocation.

## Integration points
It registers with `module_siox_driver()` under the driver name `gpio-siox`. It exposes a gpiolib IRQ domain for input lines but has no parent platform IRQ; IRQ events are derived from SIOX polling/transfer callbacks.

## Risks
Output writes only affect the next SIOX cycle, not immediate hardware state. IRQ status is synthesized from sampled data, so missed SIOX cycles or stale cached data affect edge detection. Direction is fixed and returns `-EINVAL` for attempts to use input lines as outputs or output lines as inputs. The IRQ type array has 20 entries, but only input offsets are meaningful for generated interrupts.

## Test/build signals
Build coverage requires SIOX support. Runtime tests should verify 12 input and 8 output direction enforcement, output staging into `set_data`, input cache updates from `get_data`, rising/falling/high/low interrupt synthesis, nested IRQ delivery, IRQ mask/unmask behavior, and sleepable gpiochip behavior.
