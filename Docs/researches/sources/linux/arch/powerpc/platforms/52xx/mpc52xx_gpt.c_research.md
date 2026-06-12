# Research: sources/linux/arch/powerpc/platforms/52xx/mpc52xx_gpt.c

## Purpose
This is the multifunction driver for MPC52xx General Purpose Timers. It exposes GPT pins as optional GPIO controllers, single-line cascaded IRQ controllers, general-purpose timers, and GPT0-based watchdog support.

## Important APIs/Data Structures
`struct mpc52xx_gpt_priv` holds per-device state including the mapped registers, optional irq domain, GPIO chip, IPB frequency, and watchdog mode bits. Public timer APIs include `mpc52xx_gpt_from_irq()`, `mpc52xx_gpt_start_timer()`, `mpc52xx_gpt_stop_timer()`, and `mpc52xx_gpt_timer_period()`. The watchdog path registers `/dev/watchdog`.

## Control Flow
`mpc52xx_gpt_probe()` allocates state, maps registers, reads bus frequency, conditionally sets up GPIO and IRQ mode, adds the device to a global GPT list, and enables watchdog behavior if DT marks the device as watchdog-capable. IRQ setup installs a chained handler and a one-entry irq domain. Timer start converts a requested nanosecond period into prescaler/count values and programs the mode/count registers, while watchdog control reserves GPT0 from normal timer use. Driver registration happens at `subsys_initcall`, with watchdog misc-device registration at `device_initcall`.

## Dependencies
Depends on gpiolib, irq-domain APIs, OF resources/properties, platform-driver infrastructure, watchdog misc-device support, and MPC52xx bus-frequency helpers.

## Integration Points
Used by board code and other drivers through exported timer helpers and IRQ lookup by GPT interrupt. DT properties like `gpio-controller`, `interrupt-controller`, `fsl,has-wdt`, and `fsl,wdt-on-boot` decide which facets are active.

## Risks
One hardware block serves multiple roles, so watchdog use can intentionally block timer use. GPIO output and IRQ input are not fully independent. Period calculations assume valid IPB clock input and can reject large intervals or misbehave if firmware clocking is wrong.

## Test/Build Signals
Build signals are platform-driver registration, exported timer symbols, and optional watchdog misc-device registration. Runtime signals include probe-time mode announcements, watchdog registration logs, and explicit errors on malformed IRQ specs or GPIO/watchdog setup failures.
