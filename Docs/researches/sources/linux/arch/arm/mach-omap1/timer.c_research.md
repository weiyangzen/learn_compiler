# Research: sources/linux/arch/arm/mach-omap1/timer.c

## Purpose
Registers OMAP1 dual-mode timers as platform devices and provides a low-level callback for switching their clock source.

## Important APIs/data structures
- `omap1_dm_timer_set_src()`: writes the timer source selection bits in `MOD_CONF_CTRL_1`.
- `omap1_dm_timer_init()`: `arch_initcall` that allocates and registers eight `omap_timer` platform devices for OMAP16xx.
- Per-device `struct resource` arrays and dynamically allocated `struct dmtimer_platform_data`.

## Control flow
At `arch_initcall`, the code exits early unless running on OMAP16xx. It loops over timer IDs 1-8, selects hardcoded base address and IRQ per timer, allocates a platform device, adds MMIO/IRQ resources, allocates platform data, installs the `set_timer_src` callback plus capability flags, and finally registers the device. Errors free the partially built device/data and abort initialization.

## Dependencies
Depends on platform device APIs, OMAP DM timer platform-data definitions, low-level OMAP1 MMIO helpers, and SoC detection.

## Integration points
Provides the machine-layer registration needed for the generic OMAP DM timer driver to bind on OMAP1/16xx parts. The `set_timer_src` hook lets the driver reprogram timer input clocks through machine-specific register layout.

## Risks
The file hardcodes base addresses, IRQs, and a small MMIO resource size for each timer. A failure in the middle stops later timer registration. Platform-data allocation/copying is manual but straightforward.

## Test/build signals
A successful `arch_initcall` yields eight registered `omap_timer` platform devices on OMAP16xx. Failures produce `pr_err` or `dev_err` messages. Build is relevant only when the OMAP timer platform infrastructure is enabled.
