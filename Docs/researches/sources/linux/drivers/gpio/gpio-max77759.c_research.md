# Research: sources/linux/drivers/gpio/gpio-max77759.c

## Purpose
This driver exposes the two GPIO lines of the Maxim MAX77759 MFD through gpiolib and provides nested GPIO interrupt support for the `GPI` parent interrupt. It talks to the PMIC's MaxQ block for GPIO direction/value/trigger state and uses the parent MFD regmap for interrupt status and masking.

## Important APIs/Data Structures
`struct max77759_gpio_chip` owns the parent `struct max77759`, the `"maxq"` regmap, `struct gpio_chip`, a MaxQ mutex, and deferred IRQ mask/trigger state. The GPIO operations are `max77759_gpio_get_direction()`, `max77759_gpio_direction_input()`, `max77759_gpio_direction_output()`, `max77759_gpio_get_value()`, and `max77759_gpio_set_value()`. MaxQ access is wrapped by `max77759_gpio_maxq_gpio_control_read/write()` and `max77759_gpio_maxq_gpio_trigger_read/write()`. `max77759_gpio_irq_chip` supplies immutable irqchip callbacks for mask, unmask, type setup, bus locking, sync unlock, and `/proc/interrupts` naming.

## Control Flow
`max77759_gpio_probe()` allocates private state, obtains the parent `"maxq"` regmap and named `GPI` IRQ, initializes mutexes, configures a sleeping two-line GPIO chip with names `GPIO5` and `GPIO6`, attaches a threaded gpio irqchip, registers the chip, and requests the parent IRQ. Direction and value operations read the MaxQ control byte, edit per-line direction/output bits, and write back only when state changes. IRQ type and mask callbacks only update cached fields while the irq bus is locked; `max77759_gpio_bus_sync_unlock()` serializes MaxQ trigger updates and regmap interrupt mask updates. The threaded parent handler repeatedly reads `UIC_INT1`, acknowledges pending GPIO bits by writing a single bit, and calls `handle_nested_irq()` for the mapped child line.

## Dependencies
The file depends on the MAX77759 MFD definitions and `max77759_maxq_command()`, the parent device's `"maxq"` regmap, platform IRQ naming, gpiolib, regmap, irqchip helpers, and OF/platform device matching. GPIO access is marked `can_sleep` because MaxQ/regmap operations can sleep.

## Integration Points
The platform device can bind by `maxim,max77759-gpio` or `"max77759-gpio"`. Child GPIO IRQs are integrated as a gpiolib irq domain with no automatic parent handler, because the driver directly requests a shared threaded parent IRQ. The driver assumes the parent MFD device supplies both `dev_get_drvdata()` as `struct max77759` and a `"maxq"` regmap.

## Risks
The GPIO input status bit does not reflect output pin state, so `get` must track direction and read either input or output state from the control byte. IRQ type changes force the relevant GPIO to input in the sync-unlock path, which can surprise users expecting output configuration to persist. The IRQ handler acknowledges one bit at a time and ignores regmap write failures in the ack path. Cached mask/trigger state must remain synchronized with hardware; failed bus-sync writes leave the changed flags set only until the unlock path exits.

## Test/Build Signals
Build coverage comes from compiling the MAX77759 GPIO driver with the MAX77759 MFD, gpiolib, regmap, and IRQ support enabled. Runtime signals are successful probe messages or absence of `Failed to add GPIO chip` / `Failed to request IRQ` errors, visible GPIO line names, working direction/value operations, and correct edge IRQ delivery for rising or falling triggers only.
