# Research: sources/linux/include/linux/mfd/wm831x/watchdog.h

## Purpose
This header defines the WM831x watchdog register bit fields. It gives the watchdog driver the masks needed to enable the watchdog, select debug/sleep behavior, trigger a reset kick, configure primary and secondary timeout actions, and choose the timeout period.

## Important APIs/Data Structures
There are no functions or structs. The central API is the `Watchdog` register field set: `WM831X_WDOG_ENA`, `WM831X_WDOG_DEBUG`, `WM831X_WDOG_RST_SRC`, `WM831X_WDOG_SLPENA`, `WM831X_WDOG_RESET`, `WM831X_WDOG_SECACT_MASK`, `WM831X_WDOG_PRIMACT_MASK`, and `WM831X_WDOG_TO_MASK`, with shift and width macros.

## Control Flow
The header itself has no control flow. The expected watchdog-driver sequence is to program primary and secondary actions, select a timeout, enable the watchdog, and periodically write the reset bit to service it. Timeout events surface through the WM831x IRQ map.

## Dependencies
The file is self-contained. Policy values for primary and secondary actions are defined in `pdata.h` through `enum wm831x_watchdog_action` and `struct wm831x_watchdog_pdata`.

## Integration Points
The watchdog register fields integrate with platform watchdog policy, Linux watchdog device operations, suspend behavior through `WDOG_SLPENA`, and the `WM831X_IRQ_WDOG_TO` interrupt constant from `irq.h`.

## Risks
Action fields are only two bits wide and must match the platform-data enum values. Incorrect timeout programming can either cause premature resets or leave the system insufficiently protected. Debug and sleep-enable bits change watchdog behavior across low-power/debug states and need explicit policy.

## Test/Build Signals
Build signals include successful compilation of the WM831x watchdog driver. Runtime signals include watchdog device registration, timeout setting acceptance, successful keepalive writes using `WM831X_WDOG_RESET`, correct interrupt or reset behavior on expiry, and expected suspend/debug handling.
