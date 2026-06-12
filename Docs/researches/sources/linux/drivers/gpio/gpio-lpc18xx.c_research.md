# Research: sources/linux/drivers/gpio/gpio-lpc18xx.c

## Purpose
This driver supports NXP LPC18xx/LPC43xx GPIO controllers and their optional GPIO pin interrupt controller. It exposes 8 ports of 32 GPIOs and can create a hierarchical IRQ domain for the first eight pin-interrupt channels.

## Important APIs/Data Structures
`struct lpc18xx_gpio_chip` stores the gpiochip, GPIO base, optional pin interrupt controller, and direction lock. `struct lpc18xx_gpio_pin_ic` stores interrupt-controller base, domain, raw lock, and back-pointer to the gpiochip. Important functions include pin-IC mask/unmask/eoi/set_type/domain_alloc, GPIO set/get/direction helpers, and probe/remove.

## Control Flow
Probe maps the `"gpio"` resource by name or resource 0 for compatibility, enables the clock, registers the 256-line gpiochip, and then attempts pin-IC registration. Pin-IC probe finds the parent IRQ domain, maps the `"gpio-pin-ic"` resource, creates a hierarchical domain, and maps local hwirqs 0-7 to parent NVIC IRQs 32-39. Remove deletes the IRQ domain if present.

## Dependencies
It depends on OF address/IRQ APIs, irqdomain hierarchy, clocks, pinctrl generic request/free helpers, platform MMIO, and gpiolib.

## Integration Points
The OF compatible is `nxp,lpc1850-gpio`. The pin interrupt controller is optional; GPIO registration succeeds even when pin-IC setup fails. Parent IRQ mapping expects a Cortex-M NVIC-style parent domain.

## Risks
Pin-IC setup failure is intentionally ignored after gpiochip registration, so systems can silently lack GPIO IRQ support. Direction register updates are protected, but byte-level value accesses are direct. `lpc18xx_gpio_pin_ic_isel` has inverted set naming relative to the bit operation, which requires care when changing trigger semantics.

## Test/Build Signals
Build signals include platform driver registration and irqdomain APIs. Runtime validation should cover named and legacy resource lookup, clock-enable failure, 256-line registration, hierarchical IRQ allocation, edge/level trigger programming, parent mask/unmask/eoi forwarding, and IRQ domain removal.
