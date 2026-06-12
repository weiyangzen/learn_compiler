# Research: sources/linux/drivers/watchdog/omap_wdt.h

## Purpose
This header defines the OMAP watchdog register offsets and timeout conversion constants used by `omap_wdt.c`.

## Important APIs/data structures
Register macros include `OMAP_WATCHDOG_REV`, `OMAP_WATCHDOG_CNTRL`, `OMAP_WATCHDOG_CRR`, `OMAP_WATCHDOG_LDR`, `OMAP_WATCHDOG_TGR`, `OMAP_WATCHDOG_WPS`, and `OMAP_WATCHDOG_SPR`. Timeout limits are `TIMER_MARGIN_MIN`, `TIMER_MARGIN_DEFAULT`, and `TIMER_MARGIN_MAX`. `PTV`, `GET_WLDR_VAL(secs)`, and `GET_WCCR_SECS(val)` convert between seconds and the 32 kHz up-counter load/current values.

## Control flow
The header has no runtime control flow. The implementation uses these macros during start, ping, timeout programming, and time-left reporting.

## Dependencies
It has no external include dependency beyond normal C preprocessing. It assumes a 32 kHz watchdog clock and the selected prescaler value.

## Integration points
`omap_wdt.c` relies on this header as the hardware register contract. The conversion macros determine the watchdog core timeout bounds and the values written to `OMAP_WATCHDOG_LDR`.

## Risks
The conversion macros assume a fixed 32 kHz source and `PTV` of zero. Changing prescaler behavior in the implementation without updating these macros would misreport timeouts and time-left. The maximum advertised timeout is policy-driven to one day, not the absolute longest possible prescaled hardware duration.

## Test/build signals
Build signals are successful inclusion by `omap_wdt.c`. Runtime signals include correct load-register values for configured timeouts and `GET_WCCR_SECS()` returning plausible seconds from the current counter register.
