# Research: sources/linux/drivers/gpio/gpio-tc3589x.c

## Purpose
This driver exposes GPIOs on the ST-Ericsson/Toshiba TC3589x MFD. It supports GPIO value and direction control, open-drain/open-source/push-pull configuration, and nested threaded GPIO interrupts.

## Important APIs/Data Structures
`struct tc3589x_gpio` stores a gpiochip, parent `struct tc3589x`, mutex-protected IRQ register caches, and old cache copies. GPIO callbacks are defined in `template_chip`. The irqchip uses cached register indices `REG_IBE`, `REG_IEV`, `REG_IS`, `REG_IE`, and `REG_DIRECT`.

## Control Flow
GPIO access reads or writes TC3589x GPIO data/direction registers using parent MFD helpers. `tc3589x_gpio_irq_set_type()` mutates the cache for edge/level polarity. Bus lock/unlock serializes and flushes changed cached registers to hardware. The threaded IRQ handler reads masked interrupt status banks, invokes `handle_nested_irq()` for each mapped line, and clears interrupt status. Probe obtains the parent MFD object and IRQ, resets the GPIO module, disables direct keyboard interrupts, requests the threaded IRQ, configures `gpio_irq_chip`, and registers the gpiochip.

## Dependencies
It depends on the TC3589x MFD API, platform devices, OF presence, gpiolib, nested threaded IRQ support, and pinconf parameters.

## Integration Points
The driver is instantiated as `tc3589x-gpio` by the MFD core. Its IRQ domain is owned by gpiolib, while the physical IRQ is requested directly by this child driver.

## Risks
Cache writes in `tc3589x_gpio_irq_sync_unlock()` ignore individual `tc3589x_reg_write()` failures. Probe requires a DT node even if a board could provide platform data. Direct keyboard interrupt masking is documented as a TC35894 workaround and may affect variants differently.

## Test/Build Signals
Build requires the parent MFD header and gpiolib IRQ helpers. Runtime tests should cover direction, value writes using block-write mask format, drive mode configs, each IRQ trigger type, and correct clearing of banked interrupt status.
