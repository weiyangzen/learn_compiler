# Research: sources/linux/arch/arm/mach-pxa/mfp-pxa2xx.c

## Purpose
- Runtime configurator for PXA2xx multifunction pins. It validates MFP descriptors, programs GPIO/alternate-function registers, and derives low-power wakeup behavior from the encoded pin configuration.

## Important APIs/Data Structures
- Prominent symbols in this file include `pxa2xx_mfp_config`, `pxa2xx_mfp_set_lpm`, `gpio_set_wake`, `pxa25x_mfp_init`, `keypad_set_wake`, `pxa27x_mfp_init`, `pxa2xx_mfp_suspend`, `pxa2xx_mfp_resume`, `pxa2xx_mfp_syscore_ops`, `pxa2xx_mfp_syscore`.
- The MFP headers encode pin muxing and low-power behavior as packed configuration words rather than imperative code, so board files pass arrays of descriptors into generic helpers.

## Control Flow
- Runtime behavior is centered on `__mfp_config_gpio()`, `__mfp_validate()`, `pxa2xx_mfp_config()`, `pxa2xx_mfp_set_lpm()`, `gpio_set_wake()`, `pxa25x_mfp_init()`.
- Build-time/boot-time handoff points present here include postcore initcall, core initcall.

## Dependencies
- Local dependencies visible in this file are `pxa2xx-regs.h`, `mfp-pxa2xx.h`, `mfp-pxa27x.h`, `generic.h`.
- External dependencies are mostly Linux core headers for `linux/gpio.h`, `linux/gpio-pxa.h`, `linux/module.h`, `linux/kernel.h`, `linux/init.h`, `linux/io.h`, `linux/syscore_ops.h`, `linux/soc/pxa/cpu.h`.

## Integration Points
- Suspend/resume integration uses syscore hooks, which means this code runs outside normal device-driver ordering and must preserve hardware state itself.

## Risks
- The main risk is maintenance drift in old machine code that depends on compile-time constants more than runtime discovery.

## Test/Build Signals
- Observable build/boot signal comes from the early hook points in this file: postcore initcall, core initcall.
