# Research: sources/linux/drivers/watchdog/meson_wdt.c

## Purpose
Amlogic Meson watchdog driver for older Meson6/Meson8b-style watchdog IP. It handles timeout programming, keepalive, stop/start, and restart.

## Important APIs/data structures
- `struct meson_wdt_data` carries SoC-specific enable bit and clock rate.
- `struct meson_wdt_dev` stores watchdog_device, MMIO base, and match data.
- `meson_wdt_ops` implements start, stop, ping, set_timeout, and restart.

## Control flow
Probe maps MMIO, selects OF data, initializes watchdog ranges/defaults, applies module timeout and nowayout, and registers. Set-timeout writes timeout count into `MESON_WDT_TC` while preserving reset control bits. Start programs timeout then enables the watchdog. Ping writes `MESON_WDT_RESET`. Stop clears the enable bit. Restart programs a very short timeout, starts the watchdog, and waits for reset.

## Dependencies
Depends on OF match data, platform MMIO, watchdog core, and Meson watchdog register layout.

## Integration points
Matches `amlogic,meson6-wdt` and `amlogic,meson8b-wdt` style data. The watchdog core exposes userspace ABI and restart handling.

## Risks
Older SoC variants differ in enable bit and clock rate, so match data must be correct. Restart intentionally relies on watchdog expiry after a short timeout. Direct register updates must preserve unrelated reset-control bits.

## Test/build signals
Build with OF and watchdog support. Runtime tests should verify timeout count conversion, start/stop/ping, restart reset, and behavior across supported compatibles.
