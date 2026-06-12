# Research: sources/linux/drivers/pinctrl/bcm/pinctrl-iproc-gpio.c

## Purpose
This file implements the Broadcom iProc GPIO controller with optional IRQ support, pinctrl pinconf registration, pull-up/down configuration, and drive-strength configuration. It serves several iProc-family compatibles with small feature differences.

## Important APIs/Data Structures
`struct iproc_gpio` owns the `gpio_chip`, MMIO base, optional IO-control base, raw lock, bank count, pinctrl device/descriptor for pinconf, and feature flags. Register macros describe GPIO data, direction, interrupt, pull, resistor, and drive-strength offsets. `enum iproc_pinconf_param` adds custom pinconf parameters, while `enum iproc_pinconf_ctrl_type` selects AON versus CDRU IO-control layout. `iproc_gpio_irq_chip` implements the nested irqchip operations.

## Control Flow
`iproc_gpio_probe()` maps the GPIO register block, optionally maps an IO-control block, reads the required `ngpios` property, initializes the gpiochip callbacks, wires optional parent IRQ support, adds the gpiochip, and registers pinconf unless the compatible disables it. GPIO callbacks update output-enable/data registers under a raw lock. IRQ handling reads masked status per bank, dispatches line IRQs, and supports type, mask, unmask, and ack operations. Pinconf get/set routes generic pull and drive-strength requests to hardware-specific helpers.

## Dependencies
The file depends on gpiolib, gpio irqchip helpers, pinctrl/pinconf core, OF properties, platform resources, raw spinlocks, and MMIO accessors. Optional pinmux coordination depends on a `gpio-ranges` property that enables `gpiochip_generic_request/free` style interaction through pinctrl.

## Integration Points
Supported OF compatibles include generic iProc GPIO variants such as Cygnus, NSP, Stingray, and BCM NSP forms declared in the match table. GPIO consumers use the registered gpiochip; IRQ consumers use the optional gpiochip IRQ domain; pinconf consumers use the registered pinctrl device for bias and drive strength where supported.

## Risks
Feature differences are compatible-specific: NSP disables drive strength, Stingray disables pinconf entirely, and IO-control register layout differs by controller type. Incorrect `ngpios` values affect bank calculation and register addressing. IRQ type programming touches several interrupt registers and must stay synchronized with mask/ack behavior. Pull and drive-strength helpers have disabled-parameter maps, so unsupported settings must fail rather than silently write nonexistent registers.

## Test/Build Signals
The driver registers at `arch_initcall_sync(iproc_gpio_init)`. Build signals include gpiolib, irqchip, and pinconf API compatibility. Runtime signals include a valid `ngpios` property, successful gpiochip registration, optional IRQ delivery when a parent IRQ exists, pinconf registration except on Stingray, and correct rejection of disabled pinconf parameters on variants that lack them.
