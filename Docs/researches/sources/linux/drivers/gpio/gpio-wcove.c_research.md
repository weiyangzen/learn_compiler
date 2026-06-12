# Research: sources/linux/drivers/gpio/gpio-wcove.c

## Purpose

This file implements the GPIO controller for Intel Whiskey Cove PMICs. It exposes 94 virtual GPIO numbers, with the first 13 physical pins supporting GPIO and interrupt operations. The driver uses the parent PMIC regmap and regmap-irq infrastructure, and installs a nested GPIO IRQ domain driven by a threaded parent interrupt.

## Important APIs/Data Structures

`struct wcove_gpio` contains the bus lock, gpio chip, device pointer, PMIC regmap, parent regmap irq data, and deferred IRQ update fields. Register helpers `to_reg` and `to_ireg` translate GPIO numbers to control and IRQ status/mask registers. GPIO callbacks cover direction, value, direction query, and drive configuration. IRQ functions include `wcove_irq_type`, `wcove_irq_mask`, `wcove_irq_unmask`, `wcove_bus_lock`, `wcove_bus_sync_unlock`, and `wcove_gpio_irq_handler`.

## Control Flow

Probe retrieves the parent `struct intel_soc_pmic`, platform IRQ, and parent virtual IRQ. It initializes the gpio chip, attaches `wcove_irqchip` to `chip.irq`, requests a threaded IRQ handler, registers the gpio chip, then unmasks both GPIO interrupt groups. GPIO direction and value operations read or write per-pin control registers. IRQ mask/type operations only stage changes; `wcove_bus_sync_unlock` writes the pending interrupt control and mask updates after the irq core releases the bus lock. The threaded handler reads both status bytes, dispatches nested IRQs for pending bits, acknowledges them, and loops until status clears.

## Dependencies

Dependencies include gpiolib, generic irq helpers, regmap, regmap-irq, platform devices, the Intel SoC PMIC MFD interface, mutex locking, threaded IRQs, seq_file debug output, and pin configuration constants for open-drain or push-pull drive.

## Integration Points

The driver binds `"bxt_wcove_gpio"` platform devices created by the Whiskey Cove PMIC MFD. It uses `pmic->regmap` for register access and `pmic->irq_chip_data` to resolve the parent virtual IRQ. Gpiolib consumers see a sleepable chip, while IRQ consumers receive nested child interrupts from the gpio irq domain.

## Risks

Only GPIOs below 13 are real physical pins; helpers return success or default values for higher virtual GPIOs, which can hide invalid consumer use. IRQ update state is shared in `struct wcove_gpio`, so it depends on irq bus locking for one-at-a-time updates. The handler must acknowledge status bits after nested handling or interrupts will retrigger. Parent PMIC driver data and regmap irq data are hard requirements.

## Test/Build Signals

Build signals include `module_platform_driver(wcove_gpio_driver)`, `MODULE_ALIAS("platform:bxt_wcove_gpio")`, and `MODULE_DESCRIPTION("Intel Whiskey Cove GPIO Driver")`. Runtime checks should cover parent PMIC discovery, parent IRQ resolution, 94-line chip registration, 13-line physical GPIO behavior, interrupt masking/type staging, threaded IRQ dispatch, and debugfs register reporting when enabled.
