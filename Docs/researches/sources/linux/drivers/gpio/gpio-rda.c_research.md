# Research: sources/linux/drivers/gpio/gpio-rda.c

## Purpose
`gpio-rda.c` provides GPIO and optional interrupt support for RDA Micro GPIO banks, notably `rda,8810pl-gpio`. Each bank has up to 32 GPIOs, but only the lower 8 bits are interrupt-capable.

## Important APIs/data structures
`struct rda_gpio` embeds `struct gpio_generic_chip`, stores the MMIO base, a spinlock for read-modify-write updates, and the optional parent IRQ. Generic GPIO setup is done through `gpio_generic_chip_init()` with data, set, clear, direction-out, and direction-in registers. The immutable `rda_gpio_irq_chip` provides ack, mask, unmask, and type configuration.

## Control flow
Probe reads `ngpios`, obtains an optional IRQ, maps the MMIO resource, initializes the generic GPIO chip, and conditionally wires the GPIO IRQ chip if a parent IRQ exists. GPIO data and direction operations are mostly handled by the generic GPIO helper. Interrupt type configuration writes the RDA interrupt control set/clear registers to select rising, falling, both-edge, level-high, or level-low mode. Unmask replays the stored trigger type before enabling a line. The chained parent handler reads interrupt status, masks to the lower 8 interrupt-capable bits, and dispatches each pending line through the gpio IRQ domain.

## Dependencies
The driver depends on platform MMIO resources, firmware property `ngpios`, gpiolib generic helpers, chained IRQ handling, and spinlock-protected register updates. It uses relaxed MMIO accesses throughout.

## Integration points
The OF match table exposes `rda,8810pl-gpio`. Gpiolib receives a dynamically numbered GPIO controller. When the optional parent IRQ is present, the driver exposes a child IRQ domain and uses `rda_gpio_irq_handler()` as the parent handler.

## Risks
Only lower 8 GPIOs can generate interrupts; callers expecting IRQs from higher lines will not see pending bits. `rda_gpio_irq_set_type()` assigns edge handlers only for rising/falling flags and level handlers for level flags; both-edge is configured in hardware but does not match the explicit edge-handler branch. Incorrect `ngpios` firmware data can expose nonexistent lines. Register updates are protected, but direct set/clear writes rely on hardware write-one semantics.

## Test/build signals
Build checks should cover `gpio_generic_chip_init()` availability and the OF platform driver path. Runtime signals include successful `ngpios` parsing, GPIO get/set/direction behavior, optional operation without an IRQ, interrupt delivery from lower 8 lines, and rejection of invalid IRQ trigger types.
