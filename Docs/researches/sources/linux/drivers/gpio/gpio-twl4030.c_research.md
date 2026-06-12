# Research: sources/linux/drivers/gpio/gpio-twl4030.c

## Purpose
This driver exposes GPIOs on TWL4030/TPS659x0 PMICs and optionally two LED pins as output-only GPIOs. It also configures pull-up/down and debounce settings and sets up GPIO IRQ dispatch through the TWL SIH interrupt helper.

## Important APIs/Data Structures
`struct gpio_twl4030_priv` embeds the gpiochip, mutex, IRQ base, usage bitmask, direction cache, and output-state cache. Helper functions wrap TWL I2C GPIO register reads/writes. LED GPIO behavior is controlled through cached `LEDEN` state and PWM initialization.

## Control Flow
Probe allocates private data, allocates legacy IRQ descriptors when built-in, creates an irqdomain, calls `twl4030_sih_setup()`, fills the gpiochip, parses OF platform data, programs pulls and debounce, optionally extends `ngpio` by two LED outputs, registers the gpiochip, and applies an OMAP3 WLAN power quirk. GPIO request turns on the GPIO module on first use or initializes LED PWM mode for LED offsets. Free turns the GPIO module off on last non-LED use. Direction/get/set operations are mutex-serialized and use cached direction/output state where needed.

## Dependencies
It depends on the TWL MFD API, I2C register access, OF properties, legacy IRQ descriptor allocation, irqdomain simple ops, gpiolib, and optional OMAP3 machine matching.

## Integration Points
It binds to `ti,twl4030-gpio` and platform alias `twl4030_gpio`. It is registered at `subsys_initcall`, reflecting early board dependency on PMIC GPIOs.

## Risks
The driver cannot dispatch IRQs when built as a module. `twl_get_direction()` treats any positive output-direction return as an error because it checks `if (ret)`, so output direction can be misreported as failure. Usage accounting and GPIO module power are tied to request/free discipline.

## Test/Build Signals
Build requires TWL MFD support. Runtime tests should cover built-in IRQ setup, module no-IRQ behavior, pull/debounce DT properties, LED GPIO offsets, request/free power gating, and the OMAP3 WLAN GPIO quirk.
