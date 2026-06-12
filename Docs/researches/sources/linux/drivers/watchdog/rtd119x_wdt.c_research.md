# Research: sources/linux/drivers/watchdog/rtd119x_wdt.c

## Purpose
This built-in platform driver supports the Realtek RTD129x watchdog block. It controls a simple MMIO watchdog with enable/disable magic values, a clear register, and a timeout overflow register.

## Important APIs/Data Structures
- `struct rtd119x_watchdog_device` embeds `struct watchdog_device`, MMIO base, and clock pointer.
- `RTD119X_TCWCR`, `TCWTR`, and `TCWOV` are control, clear, and overflow registers.
- Enable/disable values are `0xff` and `0xa5` in the low control byte.
- Watchdog ops provide start, stop, ping, and set_timeout.

## Control Flow
Probe maps registers, enables the clock, fills watchdog fields, computes `max_timeout` from the 32-bit overflow register and clock rate, stops on reboot, sets drvdata, clears the watchdog, programs the default 120-second timeout, stops the hardware, and registers with watchdog core. Ping clears the watchdog and then calls start, so a keepalive also ensures the enable bits are set. Timeout writes `seconds * clk_rate` into the overflow register.

## Dependencies
- OF compatible `realtek,rtd1295-watchdog`.
- MMIO resource and enabled clock.
- Built-in platform-driver registration (`builtin_platform_driver`).
- Watchdog core.

## Integration Points
The driver is always built in when configured and uses watchdog core for userspace exposure. It does not define module metadata because it uses `builtin_platform_driver()`.

## Risks
- `watchdog_info.options` is zero despite implementing start/stop/ping/set_timeout operations; userspace capability reporting is minimal.
- Timeout multiplication uses clock rate directly, so overflow or inaccurate clock data can misprogram timeout.
- Probe unconditionally stops the watchdog after setting timeout, which may disable a bootloader-enabled watchdog.
- There is no nowayout/module parameter handling in this driver.

## Test/Build Signals
Build requires OF/platform, clk, MMIO, and watchdog core support. Runtime validation should verify enable/disable magic values, timeout calculation against the actual clock, ping behavior re-enabling the watchdog, and built-in init ordering.
