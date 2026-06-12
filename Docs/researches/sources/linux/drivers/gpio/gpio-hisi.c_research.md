# Research: sources/linux/drivers/gpio/gpio-hisi.c

## Purpose
This driver exposes a HiSilicon GPIO controller, including optional GPIO-backed interrupt support, through gpiolib. It targets ACPI `HISI0184` and Device Tree `hisilicon,ascend910-gpio` devices and uses the generic MMIO GPIO helper for ordinary input, output, and direction operations.

## Important APIs/Data Structures
`struct hisi_gpio` owns the `gpio_generic_chip`, MMIO base, device pointer, line count, and parent IRQ. Register definitions cover data set/clear, direction set/clear, interrupt enable/mask/type/polarity/status/EOI, debounce, and dual-edge configuration. Important callbacks are `hisi_gpio_set_config`, `hisi_gpio_irq_set_type`, mask/unmask/enable/disable/ack helpers, and `hisi_gpio_irq_handler`.

## Control Flow
Probe requires exactly one child node, maps resource 0, reads child `ngpios`, gets the indexed IRQ, initializes `gpio_generic_chip`, sets `set_config`, assigns dynamic base, and optionally wires a chained GPIO IRQ chip. Interrupt dispatch reads `HISI_GPIO_INTSTATUS_WX`, iterates set bits up to 32, and forwards each child interrupt through the gpio IRQ domain.

## Dependencies
The file depends on `linux/gpio/driver.h`, `linux/gpio/generic.h`, firmware properties, platform resources, ACPI/OF match tables, and generic IRQ flow handlers.

## Integration Points
It integrates with platform driver probing, ACPI/DT matching, pinconf debounce via `PIN_CONFIG_INPUT_DEBOUNCE`, gpiolib, and the irqchip resource helper path. `gpio_generic_chip_init` supplies most GPIO methods while this file supplies HiSilicon-specific IRQ and debounce behavior.

## Risks
Probe rejects any firmware description with more or fewer than one child node. `platform_get_irq()` is assigned during child-node iteration, so malformed child ordering or missing IRQs can disable interrupts silently when `irq <= 0`. Dual-edge has priority over other interrupt type registers, making type changes sensitive to stale `INT_DEDGE_ST` bits.

## Test/Build Signals
Build is exercised by compiling the platform driver and its ACPI/OF tables. Runtime signals include successful `devm_gpiochip_add_data`, debug visibility through registered gpiochip lines, interrupt delivery for all supported trigger types, and debounce configuration returning `-ENOTSUPP` for unsupported pinconf parameters.
