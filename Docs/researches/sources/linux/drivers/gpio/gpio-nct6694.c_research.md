# Research: sources/linux/drivers/gpio/gpio-nct6694.c

## Purpose
This driver exposes the Nuvoton NCT6694 USB-attached GPIO controller as a Linux `gpio_chip` with nested interrupt support. Each platform device instance represents one 8-line GPIO group selected through the parent MFD's `gpio_ida`.

## Important APIs/Data Structures
`struct nct6694_gpio_data` stores the parent `struct nct6694`, `gpio_chip`, normal and IRQ mutexes, cached register byte, cached rising/falling trigger masks, group id, and mapped parent IRQ. GPIO operations use `nct6694_read_msg()` and `nct6694_write_msg()` with `struct nct6694_cmd_header` offsets such as `NCT6694_GPO_DIR`, `NCT6694_GPI_DATA`, `NCT6694_GPO_DATA`, and interrupt status/clear/trigger registers. The irqchip is `nct6694_irq_chip`.

## Control Flow
Probe allocates state, claims a group id, builds line names, creates an IRQ mapping from the parent interrupt domain, initializes trigger caches, installs a threaded IRQ handler, then registers the gpiochip. GPIO direction and value operations serialize USB register access through `data->lock`. `nct6694_irq_handler()` reads group status, handles every set bit through the gpio IRQ domain, and clears each status bit.

## Dependencies
The driver depends on the NCT6694 MFD parent, parent IRQ domain, Linux GPIO and IRQ subsystems, managed device resources, IDA allocation, and pinconf drive mode definitions.

## Integration Points
It integrates as a platform driver named `nct6694-gpio`, gets parent state via `dev_get_drvdata(dev->parent)`, maps parent IRQs using `NCT6694_IRQ_GPIO0 + group`, and exposes open-drain/push-pull configuration via `set_config`.

## Risks
USB message failures propagate to GPIO operations and can make value reads return negative errors. Trigger programming is cached and flushed only in irq bus sync unlock, so locking order between `irq_lock` and `lock` is important. `can_sleep` is set false even though the transport is USB/MFD-message based; any sleep behavior in `nct6694_*_msg()` would be risky from atomic contexts.

## Test/Build Signals
Build coverage requires the NCT6694 MFD headers and GPIO/IRQ support. Runtime signals include successful platform probe, correct line valid mask from `NCT6694_GPIO_VALID`, working edge interrupts, and no `Failed to get irq trigger type` or `Failed to request irq` probe errors.
