# Research: sources/linux/drivers/gpio/gpio-brcmstb.c

## Purpose
Broadcom BRCMSTB UPG GPIO platform driver. It exposes one `gpio_generic_chip` per hardware bank, supports sparse bank widths from `brcm,gpio-bank-widths`, optional interrupt-controller mode, and suspend/wake handling for wakeup-capable GPIOs.

## Important APIs and Data Structures
Key structures are `brcmstb_gpio_priv` for shared controller state, `brcmstb_gpio_bank` for each 32-line bank, and the embedded `gpio_generic_chip`. The driver uses `gpio_generic_chip_init()`, `gpiochip_add_data()`, `irq_domain_create_linear()`, chained IRQ APIs, and PM callbacks. Register helpers compute `GIO_*` offsets from bank index and register index.

## Control Flow
`brcmstb_gpio_probe()` maps MMIO, reads optional parent IRQ, validates bank count against resource size, creates each non-empty bank, masks interrupts, and registers GPIO chips. If the node is an interrupt controller, `brcmstb_gpio_irq_setup()` creates a linear domain and installs `brcmstb_gpio_irq_handler()` on the parent. IRQ demux loops banks, reads `STAT & MASK`, and dispatches mapped GPIO IRQs. Suspend saves bank registers, masks non-wake lines, and resume restores state.

## Dependencies
Depends on platform device resources, OF properties, `linux/gpio/generic.h`, irq domains, chained IRQ support, and PM wakeup APIs. MIPS big-endian builds set generic GPIO byte-order flags.

## Integration Points
OF compatible is `brcm,brcmstb-gpio`. GPIO consumers use two-cell GPIO specifiers. IRQ consumers use the driver's IRQ domain through `to_irq`. Wake integration depends on `wakeup-source` and an optional second platform IRQ.

## Risks
Empty banks still advance global GPIO numbering by 32, so consumers must match hardware numbering. Invalid offsets above a bank's real width are warned but still represented by `ngpio = 32`. IRQ cleanup manually disposes mappings; failure paths rely on `brcmstb_gpio_remove()`. Wake behavior differs when parent wake IRQ equals parent IRQ.

## Test and Build Signals
Build coverage requires GPIO generic, OF, irqdomain, chained IRQ, and PM sleep paths. Useful runtime signals include probe logs for bank base/ngpio/width, wake IRQ request failures, invalid GPIO offset warnings, and suspend/resume interrupt restoration.
