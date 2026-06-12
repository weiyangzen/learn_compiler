# Research: sources/linux/drivers/watchdog/mena21_wdt.c

## Purpose
MEN A21 watchdog driver implemented through GPIO lines. It controls enable, reset/ping, fast-mode, and bootstatus signals using GPIO descriptors.

## Important APIs/data structures
- `enum a21_wdt_gpios` indexes six required GPIOs.
- `struct a21_wdt_drv` stores GPIO descriptors and watchdog_device context.
- Static `a21_wdt` describes watchdog limits and ops.
- `a21_wdt_ops` implements start, stop, ping, and set_timeout.

## Control flow
Probe obtains GPIOs, determines bootstatus from reset-reason GPIOs, configures watchdog metadata and nowayout, and registers. Start asserts the enable GPIO. Stop deasserts it. Ping toggles the reset GPIO. Set-timeout uses fast-mode GPIO selection for shorter or longer timing and updates watchdog timeout. Shutdown stops the watchdog if allowed.

## Dependencies
Depends on platform/OF GPIO descriptors, watchdog core, and GPIO line semantics defined by MEN A21 hardware.

## Integration points
Matches OF compatible for `a21-watchdog` and registers a platform driver. The hardware integration is through board GPIO wiring rather than MMIO.

## Risks
GPIO polarity and ordering must match board description. Timeout support is coarse and controlled by fast-mode selection. Bootstatus depends on reset-reason GPIO reliability. Static watchdog_device state can be limiting if multiple devices were ever present.

## Test/build signals
Build with GPIO, OF, platform, and watchdog support. Runtime tests should verify GPIO acquisition, bootstatus GPIO interpretation, enable/disable, ping toggle, timeout mode switching, and shutdown behavior.
