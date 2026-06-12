# Research: sources/linux/drivers/parisc/lasi.c

## Purpose
`lasi.c` is the PA-RISC LASI ASIC driver. It initializes LASI interrupt routing, assigns IRQs to child devices, registers chassis LED support for LASI-based machines, and installs a power-off handler that writes the LASI power control register.

## Important APIs/Data Structures
- `lasi_choose_irq()` maps child device `sversion` values to LASI local interrupt lines.
- `lasi_init_irq()` masks LASI interrupts, clears pending requests, and resets selected onboard functions.
- `lasi_led_init()` registers LASI LEDs when `CONFIG_CHASSIS_LCD_LED` is enabled.
- `lasi_power_off()` writes LASI power control to power down the system.
- `lasi_init_chip()` is the parisc probe function and owns the `struct gsc_asic` allocation.

## Control Flow
`lasi_init()` registers a parisc driver matching LASI bus adapters. Probe allocates and fills a `gsc_asic`, reads the LASI version register, initializes LEDs, masks/resets interrupt sources, allocates a GSC transaction IRQ, requests it with `gsc_asic_intr()`, writes LASI `OFFSET_IAR`, performs common GSC setup, fixes child IRQs through `gsc_fixup_irqs()`, and registers the power-off sys-off handler.

## Dependencies
The driver depends on GSC helpers from `gsc.c`, PA-RISC PDC address validation, GSC MMIO accessors, LED registration from `led.c`, reboot/sys-off infrastructure, and parisc device matching.

## Integration Points
It is a direct consumer of `struct gsc_asic`. Child devices under LASI receive IRQs assigned by this driver, and LASI's top-level interrupt is demultiplexed by `gsc_asic_intr()`. `register_led_driver()` integrates LASI LED hardware into the common chassis LED driver.

## Risks
Device IRQ mapping is a hard-coded table keyed by hardware version and one hardware path special case. Selected device resets are unconditional or guarded only by `pdc_add_valid()`, so platform quirks matter. The sys-off handler registration has no matching unregister path in this boot-time driver.

## Test/Build Signals
Runtime signals include "Lasi version ..." boot logs, child devices receiving expected IRQs, working LASI LED registration, and successful power-off on LASI machines. Build should cover configurations with and without `CONFIG_CHASSIS_LCD_LED`.
