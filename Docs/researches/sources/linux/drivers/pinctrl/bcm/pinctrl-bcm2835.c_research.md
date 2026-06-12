# Research: sources/linux/drivers/pinctrl/bcm/pinctrl-bcm2835.c

## Purpose
This file implements the BCM2835/BCM2711/BCM7211 GPIO, pinmux, pinconf, and GPIO IRQ controller. It exposes Raspberry Pi-style GPIO pins as Linux `gpio_chip` lines, pinctrl groups, mux functions, bias/output-level pin configuration, and an irqchip backed by the GPIO event-detect registers.

## Important APIs/Data Structures
The central state is `struct bcm2835_pinctrl`, which owns the MMIO base, `gpio_chip`, `pinctrl_desc`, `pinctrl_gpio_range`, IRQ type arrays, enabled IRQ bitmaps, wake IRQs, and register locks. `enum bcm2835_fsel` and the `bcm2835_functions` names model the hardware function-select values. `bcm2835_gpio_pins`, `bcm2835_gpio_groups`, `bcm2835_pinctrl_desc`, and `bcm2711_pinctrl_desc` describe the pinctrl surface. `bcm_plat_data` selects the correct GPIO chip, descriptor, and range for `brcm,bcm2835-gpio`, `brcm,bcm2711-gpio`, and `brcm,bcm7211-gpio`.

## Control Flow
`bcm2835_pinctrl_probe()` maps the GPIO register block, selects platform data from the OF match, clears event-detect enables/status, initializes locks, registers pinctrl, adds the GPIO range, wires parent IRQs, optionally registers BCM7211 wake IRQs, and finally adds the GPIO chip. GPIO direction and value operations update `GPFSEL`, `GPSET`, `GPCLR`, and `GPLEV`. Pinmux requests call `bcm2835_pinctrl_fsel_set()`, while freeing a mux usually returns the pin to input unless `persist_gpio_outputs` preserves output mode.

## Dependencies
The driver depends on Linux GPIO, irqchip, pinctrl, pinmux, pinconf-generic, OF, platform-device, and MMIO helpers. It uses raw spinlocks for IRQ register updates and regular spinlocks around function-select writes. The legacy DT parser accepts `brcm,pins`, `brcm,function`, and `brcm,pull`, while generic pinconf bindings are attempted first.

## Integration Points
The file integrates with gpiolib through `gpiochip_add_data()` and `gpio_irq_chip`, with pinctrl through `devm_pinctrl_register()` and `pinctrl_add_gpio_range()`, and with DT through `bcm2835_pinctrl_match`. IRQ integration is chained: each parent interrupt is mapped to one of three GPIO ranges and dispatches line IRQs through the gpiochip IRQ domain.

## Risks
IRQ masking/type changes are sensitive because hardware latches event status independently from enable bits; stale events are explicitly cleared on mask. BCM2835 and BCM2711 use different pull-control mechanisms, so applying the wrong descriptor would silently misprogram bias registers. The legacy DT parser allocates multiple maps per pin and must free config payloads correctly on error. The `persist_gpio_outputs` module parameter changes pin-free behavior and can leave hardware actively driven after consumers release pins.

## Test/Build Signals
The file declares `module_platform_driver(bcm2835_pinctrl_driver)` and `MODULE_DEVICE_TABLE(of, bcm2835_pinctrl_match)`, so compile coverage requires the platform-driver, pinctrl, GPIO, and IRQ APIs to agree. Useful runtime signals are successful probe logs, GPIO range registration, interrupt delivery through all three parent groups, bias programming on both BCM2835 and BCM2711-style hardware, and DT parsing for both generic and legacy pinctrl nodes.
