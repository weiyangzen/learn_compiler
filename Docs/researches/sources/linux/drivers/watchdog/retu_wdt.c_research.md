# Research: sources/linux/drivers/watchdog/retu_wdt.c

## Purpose
This driver supports the Retu watchdog in Nokia Retu MFD devices. The hardware watchdog cannot be disabled, so the driver either lets userspace own it through watchdog core or keeps it fed with delayed work when userspace has stopped it.

## Important APIs/Data Structures
- `struct retu_wdt_dev` stores the parent `struct retu_dev`, device pointer, and delayed ping work.
- `RETU_WDT_MAX_TIMER` defines the 63-second maximum hardware value.
- `retu_wdt_ping_enable()` and `retu_wdt_ping_disable()` manage the background feed loop.
- Watchdog ops implement start, stop, ping, and set_timeout through `retu_write(RETU_REG_WATCHDOG, value)`.

## Control Flow
Probe obtains the parent Retu device, allocates a watchdog device and private state, initializes timeout bounds to 0..63 seconds, sets nowayout from `WATCHDOG_NOWAYOUT`, creates an auto-cancel delayed work item, registers with watchdog core, and then either pings once for nowayout or starts background feeding. Starting disables background feeding and writes the requested timeout. Stopping re-enables background feeding instead of turning hardware off. Ping and timeout changes write the watchdog register directly.

## Dependencies
- Parent MFD Retu device and `retu_write()` register access.
- Platform device named `retu-wdt`.
- `devm_delayed_work_autocancel()` helper.
- Watchdog core.

## Integration Points
The driver is an MFD child and registers a normal watchdog-core device with timeout, magic close, and keepalive support. It deliberately hides the hardware inability to stop by feeding in-kernel while userspace is not active.

## Risks
- Stop does not disable hardware; it schedules kernel feeding. Any delayed-work failure or long system stall can still reset the platform.
- With `CONFIG_WATCHDOG_NOWAYOUT`, background feeding is not used and ownership expectations differ.
- `min_timeout` is set to 0, so timeout-zero behavior must be understood with the parent Retu register contract.
- The driver is single-child but not global-state heavy; correctness depends on parent MFD drvdata.

## Test/Build Signals
Build requires Retu MFD headers, devm helpers, and watchdog core. Runtime tests should check start/stop transitions, delayed-work cancellation on device removal, timeout writes, nowayout behavior, and actual reset timing on Retu hardware.
