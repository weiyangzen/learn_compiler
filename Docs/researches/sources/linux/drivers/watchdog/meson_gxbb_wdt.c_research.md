# Research: sources/linux/drivers/watchdog/meson_gxbb_wdt.c

## Purpose
Amlogic Meson GXBB/T7 watchdog driver for newer watchdog IP. It uses MMIO registers for control, timeout count, reset, time-left reporting, and PM restoration.

## Important APIs/data structures
- `struct meson_gxbb_wdt` stores watchdog_device, base MMIO, and SoC parameters.
- `struct wdt_params` provides clock source/rate assumptions per compatible.
- `meson_gxbb_wdt_ops` implements start, stop, ping, set_timeout, and get_timeleft.
- Registers include CTRL, TCNT, and RSET.

## Control flow
Probe maps MMIO, selects OF match parameters, initializes watchdog limits/defaults, applies module timeout and nowayout, stops on reboot/unregister, and registers. Set-timeout writes setup count from seconds and clock parameters. Start enables clock/divider and watchdog bits. Stop clears enable. Ping writes reset register. Get-timeleft reads TCNT and converts count field to seconds. Suspend stops if active; resume reprograms and restarts if active.

## Dependencies
Depends on OF match data, platform MMIO, watchdog core, and PM callbacks.

## Integration points
Matches Amlogic GXBB-family and T7 compatibles. Integrates with watchdog core and PM sleep handling.

## Risks
Clock/divider assumptions in match data determine timeout and time-left accuracy. Time-left conversion must use the correct counter shift/mask. PM stop/restart must preserve active state without unexpectedly disabling required watchdog coverage.

## Test/build signals
Build with OF, PM, and watchdog support. Runtime tests should cover compatible-specific timing, start/stop/ping, timeleft, and suspend/resume with active/inactive watchdog states.
