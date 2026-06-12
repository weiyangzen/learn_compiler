# Research: sources/linux/drivers/pinctrl/bcm/pinctrl-nsp-gpio.c

## Purpose
This file implements the Broadcom Northstar Plus ChipCommonA GPIO controller and its related pin configuration support. It provides GPIO direction/value operations, optional IRQ handling, and a local pinctrl device for per-GPIO bias, slew, and drive-strength configuration.

## Important APIs/Data Structures
`struct nsp_gpio` holds the controller MMIO base, separate IO-control base, `gpio_chip`, local `pinctrl_desc`, pinctrl device, and raw spinlock. Register constants cover GPIO data, output enable, interrupt polarity/mask/event registers, and pinconf registers for pull, slew, hysteresis, and drive strength. The main callback sets are `gpio_chip` methods, `irq_chip` methods, `pinctrl_ops`, and `pinconf_ops`.

## Control Flow
Probe requires an `ngpios` OF property, maps the GPIO and IO-control resources, initializes the `gpio_chip`, optionally wires the parent IRQ into a GPIO IRQ domain, adds the GPIO chip, then registers the companion pinctrl device. GPIO direction updates `NSP_GPIO_OUT_EN`; get/set read or update data registers. The interrupt handler checks the shared ChipCommonA status, combines level and edge events, and calls `generic_handle_domain_irq()` for each active GPIO. Pinconf get/set converts pin numbers directly to GPIO offsets and reads or updates IO-control bits.

## Dependencies
The file depends on gpiolib, IRQ core, pinctrl generic pinconf, OF/platform helpers, and MMIO accessors. It also relies on `gpiochip_generic_request/free` and `devm_gpiochip_add_data()` for registration. Interrupt support is optional and only active when `platform_get_irq()` returns a usable IRQ.

## Integration Points
The OF compatible is `brcm,nsp-gpio-a`. GPIO consumers bind through gpiolib, interrupt consumers bind through the gpiochip IRQ domain, and pinctrl users can request generic pinconf on the local 1:1 GPIO pin space. The comment notes interaction with the NSP IOMUX controller because ChipCommonA pins must be muxed to GPIO before GPIO behavior is meaningful.

## Risks
The driver uses bit-per-GPIO register operations, so invalid or too-large `ngpios` values could address undefined bits. IRQ mask/type handling splits edge and level state across separate registers; mixed trigger changes need careful testing. Group-level pinconf callbacks currently return success without applying anything, which may hide unsupported group configuration use. Drive-strength encoding supports only discrete ranges derived from two-bit fields.

## Test/Build Signals
Build coverage should include gpiolib, pinctrl, and IRQ support. Runtime signals include successful probe of `brcm,nsp-gpio-a`, GPIO line direction/value tests, optional interrupt tests for rising/falling/high/low triggers, and pinconf reads/sets for bias, slew, and drive strength on several GPIO offsets.
