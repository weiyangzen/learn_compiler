# Research: sources/linux/drivers/watchdog/ixp4xx_wdt.c

## Purpose
Watchdog and restart driver for Intel/IXP4xx network processors. It programs OS timer watchdog registers and can operate either as a full watchdog or restart-only device depending on reset support.

## Important APIs/data structures
- `struct ixp4xx_wdt` embeds `watchdog_device` and MMIO base.
- Register offsets cover watchdog timer, enable, key, and timer status.
- `ixp4xx_wdt_ops` provides start, stop, set_timeout, and restart; `ixp4xx_wdt_restart_only_ops` exposes restart-only dummy operations.
- Fixed timer frequency is `66666000` Hz.

## Control flow
Probe maps the timer resource, initializes watchdog ranges from counter capacity and clock frequency, selects full or restart-only operations based on platform data/properties, checks reset status for bootstatus, sets nowayout, and registers the watchdog. Start writes the countdown, key, and enable bits. Stop clears enable. Set-timeout updates the watchdog timeout and reload value. Restart programs a short counter and reset enable path.

## Dependencies
Depends on platform MMIO resources, watchdog core, IXP4xx timer register semantics, and platform/OF data that indicates reset capability.

## Integration points
Registers as platform driver `ixp4xx-wdt`. It integrates with watchdog core for userspace and restart handling for system reset.

## Risks
Clock frequency is hard-coded, so incorrect assumptions affect timeout length. Some hardware configurations may only support restart, requiring dummy watchdog ops. Direct MMIO programming must preserve the right enable/reset bits. Bootstatus depends on timer status flags.

## Test/build signals
Build on IXP4xx-capable configurations. Runtime tests should cover full watchdog and restart-only modes, timeout conversion to ticks, bootstatus after watchdog reset, and restart behavior.
