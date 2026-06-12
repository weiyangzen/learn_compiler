# Research: sources/linux/drivers/watchdog/at91sam9_wdt.c

## Purpose
This driver supports AT91SAM9x watchdog hardware whose mode register is generally write-once. Because the hardware watchdog may not be stoppable, the driver uses a kernel timer to refresh hardware while userspace must refresh a longer watchdog-core timeout.

## Important APIs/Data Structures
`struct at91wdt` contains the watchdog device, MMIO base, next userspace heartbeat deadline, kernel timer, mode-register value and mask, ping interval, nowayout flag, optional IRQ, and slow clock. Important routines are `at91_wdt_init()`, `of_at91wdt_init()`, `at91_ping()`, `at91_wdt_reset()`, `at91_wdt_start()`, `at91_wdt_stop()`, `at91_wdt_set_timeout()`, `wdt_interrupt()`, `at91wdt_probe()`, and `at91wdt_remove()`.

## Control Flow
Probe allocates state, seeds default mode-register policy, maps MMIO, enables the slow clock, applies devicetree configuration, then calls `at91_wdt_init()`. Initialization compares current hardware mode with desired mode, writes it only if reset/default allows, rejects disabled hardware unless intentionally disabled, computes safe timer refresh intervals from watchdog window bounds, optionally requests an interrupt for software watchdog mode, starts the kernel ping timer, initializes watchdog timeout, and registers the watchdog device. Starting the watchdog updates the userspace deadline; the timer keeps resetting hardware until userspace misses that deadline, then stops refreshing so hardware can reset.

## Dependencies
The driver depends on platform/OF probing, MMIO, clock APIs, optional IRQ mapping, timers and jiffies, watchdog core APIs, and register definitions from `at91sam9_wdt.h`.

## Integration Points
It is selected by `AT91SAM9X_WATCHDOG` and built as `at91sam9_wdt.o`. Devicetree properties such as `atmel,max-heartbeat-sec`, `atmel,min-heartbeat-sec`, `atmel,watchdog-type`, `atmel,reset-type`, `atmel,disable`, `atmel,idle-halt`, and `atmel,dbg-halt` control mode-register setup.

## Risks
Mode-register write-once behavior means bootloader configuration can prevent Linux from applying desired settings. Hardware cannot be stopped, so module removal warns that the machine may reboot. Safe heartbeat computation can fail if min/max window values are too tight. Software-reset mode relies on IRQ delivery and `emergency_restart()`.

## Test/Build Signals
Build signals include `CONFIG_AT91SAM9X_WATCHDOG` selecting `WATCHDOG_CORE`. Runtime signals include correct devicetree parsing, timer refresh at a safe interval, watchdog registration with 1-second minimum, missed userspace heartbeat allowing hardware reset, optional IRQ path logging software reset, and remove unregistering the watchdog then deleting the timer.
