# Research: sources/linux/drivers/gpio/gpio-rtd.c

## Purpose
`gpio-rtd.c` supports Realtek DHC SoC GPIO controllers, including ISO and MISC GPIO blocks across RTD1295, RTD1395, RTD1619, and related compatibles. It provides GPIO operations, debounce configuration, and two-parent interrupt handling for assert and deassert events.

## Important APIs/data structures
`struct rtd_gpio_info` describes per-SoC register layouts: GPIO count, per-bank direction/data/interrupt/debounce offsets, debounce values, and a callback for translating debounce settings. `struct rtd_gpio` stores the gpiochip, selected info, GPIO and IRQ MMIO bases, two parent IRQs, and a raw spinlock. The immutable `rtd_gpio_irq_chip` provides enable, disable, and set_type callbacks.

## Control flow
Probe obtains two IRQ resources, match data, maps the GPIO and IRQ register ranges, fills the gpiochip, configures the gpio IRQ chip with two parents, and registers the chip. GPIO get chooses output or input data register based on the direction bit. Set and direction operations update the relevant register under a raw spinlock. Debounce accepts only predefined time values from 1 us to 30 ms and writes encoded values with write-enable bits. The parent handler chooses assert or deassert status offsets based on the parent IRQ, walks 31-line status groups, clears status, filters disabled lines, and dispatches mapped child IRQs.

## Dependencies
The driver depends on OF match data, platform MMIO resources, two parent IRQs, gpiolib IRQ support, pinconf-generic config parameters, raw spinlocks, and chained IRQ handling.

## Integration points
Compatibles map to static `rtd_gpio_info` instances. The gpiochip is dynamically numbered and uses gpiolib generic request/free. Bias configuration is delegated to `gpiochip_generic_config()`, while debounce is implemented locally.

## Risks
Different SoCs use different debounce-register packing and GPIO counts, so match-data mistakes are high-impact. Interrupt status registers use 31 GPIOs per register with bit 0 as write-enable/control, making off-by-one errors likely. The assert/deassert handler has special behavior for `IRQ_TYPE_EDGE_BOTH`, and deassert handling breaks for non-both-edge types. Only edge rising/falling/both are accepted; level IRQ requests are rejected.

## Test/build signals
Build coverage should compile with platform and gpiolib IRQ support. Runtime tests should cover all matched layouts, two IRQ parent wiring, debounce accepted/rejected values, GPIO direction-dependent get behavior, edge rising/falling/both delivery, disabled-line filtering through IE registers, and valid behavior at group boundaries around every 31 lines.
