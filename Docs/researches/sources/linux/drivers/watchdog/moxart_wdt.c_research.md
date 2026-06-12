# Research: sources/linux/drivers/watchdog/moxart_wdt.c

## Purpose
MOXART watchdog driver for a simple MMIO watchdog block. It supports start, stop, set-timeout, and restart through count/mode/enable registers.

## Important APIs/data structures
- `struct moxart_wdt_dev` contains watchdog_device, base MMIO, and clock rate.
- `moxart_wdt_ops` implements restart, stop, start, and set_timeout.
- Registers are `REG_COUNT`, `REG_MODE`, and `REG_ENABLE`.
- Module parameter `heartbeat` provides initial timeout.

## Control flow
Probe maps MMIO, obtains clock rate, initializes timeout ranges from counter capacity, applies heartbeat, sets driver data, and registers. Set-timeout converts seconds to clock ticks and writes the count register. Start writes mode/enable to begin counting. Stop disables the watchdog. Restart programs a minimal count, starts the watchdog, and waits for reset.

## Dependencies
Depends on OF compatible matching, platform MMIO, clock source or fixed rate from platform data, and watchdog core.

## Integration points
Matches `moxa,moxart-watchdog`. Userspace uses watchdog core; system restart uses the watchdog restart op.

## Risks
Timeout conversion depends on clock rate and register width. Restart waits for hardware reset. Simple enable/mode writes may not preserve unrelated bits if hardware evolves.

## Test/build signals
Build with OF/platform/watchdog support. Runtime tests should verify clock-derived ranges, count register programming, enable/disable, and restart reset.
