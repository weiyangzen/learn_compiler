# Research: sources/linux/drivers/gpio/gpio-max77620.c

## Purpose
This driver exposes GPIOs on Maxim MAX77620 and MAX20024 PMICs. It supports direction/value operations, pin configuration for drive mode and debounce, and nested GPIO interrupts through the parent PMIC interrupt line.

## Important APIs/Data Structures
`struct max77620_gpio` stores the gpiochip, parent regmap, device pointer, IRQ bus lock, per-line IRQ type, and enable state. Register access uses `GPIO_REG_ADDR(offset)`. Key routines include threaded IRQ handler, IRQ mask/unmask/set_type/bus-lock/bus-sync, GPIO direction/get/set, debounce configuration, and IRQ hardware initialization.

## Control Flow
Probe obtains the platform IRQ, allocates state, initializes the gpiochip and IRQ chip, registers the gpiochip, then requests a threaded parent IRQ. IRQ init disables all GPIO interrupts left by firmware. The IRQ handler reads the level-2 GPIO pending register and dispatches each mapped child interrupt. Bus sync writes each line's configured interrupt edge mask only when IRQ state changes.

## Dependencies
It depends on `linux/mfd/max77620.h`, regmap, threaded IRQ support, platform device IDs, and gpiolib.

## Integration Points
Platform IDs are `max77620-gpio` and `max20024-gpio`. It is an MFD child using the parent PMIC regmap and parent-provided GPIO IRQ.

## Risks
Only edge interrupt types are accepted. The driver registers the gpiochip before requesting the parent IRQ, so failure after gpiochip registration relies on devm cleanup. Debounce values are quantized into 0, 8 ms, 16 ms, or 32 ms hardware settings.

## Test/Build Signals
Build signals include platform ID table and MFD header dependency. Runtime tests should cover GPIO direction/value reads and writes, open-drain/push-pull pinconf, debounce ranges and rejection, IRQ disable initialization, threaded IRQ dispatch, and bus-sync interrupt mask updates.
