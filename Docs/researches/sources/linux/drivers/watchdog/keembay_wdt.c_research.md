# Research: sources/linux/drivers/watchdog/keembay_wdt.c

## Purpose
Intel Keem Bay SoC watchdog driver. It programs MMIO watchdog registers, handles timeout and threshold interrupts, supports pretimeout notification, and clears interrupts through an SMC call.

## Important APIs/data structures
- `struct keembay_wdt` contains watchdog_device, base MMIO, clock, and interrupt lines.
- `keembay_wdt_ops` implements start, stop, ping, set_timeout, set_pretimeout, and get_timeleft.
- Registers include watchdog load/count, interrupt threshold, enable, and safe unlock.
- `WDT_INT_CLEAR_SMC` is used with SMCCC to clear secure interrupt state.

## Control flow
Probe maps MMIO, enables clock, requests timeout and threshold IRQs, initializes watchdog limits from clock rate and `U32_MAX`, applies module timeout, configures nowayout, and registers the watchdog. Start unlocks the safe register, programs timeout and pretimeout, and enables the watchdog. Stop unlocks and disables. Ping reloads the timeout register. Threshold ISR notifies pretimeout; timeout ISR clears interrupt state via SMC.

## Dependencies
Depends on platform MMIO, clock framework, IRQ resources, ARM SMCCC, OF compatible matching, and watchdog core.

## Integration points
Matches `intel,keembay-wdt`. Integrates with watchdog core and secure firmware for interrupt clearing. PM callbacks stop active watchdogs during suspend and restore on resume.

## Risks
Secure interrupt clearing depends on firmware SMC behavior. Timeout bounds are clock-rate dependent. Pretimeout threshold must be less than timeout. PM stop/resume behavior must not violate nowayout expectations on real hardware.

## Test/build signals
Build with ARM SMCCC, clock, IRQ, OF, and watchdog support. Runtime tests should check both IRQ handlers, SMC clear success, pretimeout notification, timeleft reads, and suspend/resume restoration.
