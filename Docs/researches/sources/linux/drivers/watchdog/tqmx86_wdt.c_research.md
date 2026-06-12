# Research: sources/linux/drivers/watchdog/tqmx86_wdt.c

## Purpose
This platform driver supports the TQMx86 PLD watchdog. The hardware accepts power-of-two timeouts from 1 to 4096 seconds and cannot be stopped once started, so the driver exposes start and timeout configuration only.

## Important APIs/data structures
`struct tqmx86_wdt` stores an embedded watchdog device and mapped I/O base. `tqmx86_wdt_set_timeout()` rounds requested timeouts to a power of two and encodes them in `TQMX86_WDCFG`; `tqmx86_wdt_start()` writes the start command to `TQMX86_WDCS`.

## Control flow
Probe retrieves an I/O resource, maps it with `devm_ioport_map()`, initializes timeout range and default, applies the timeout module parameter or firmware property, forces nowayout, writes the encoded timeout to hardware, and registers with devm. Start only writes the watchdog config/status command.

## Dependencies
The driver depends on platform I/O resources, `io.h`, `log2.h` for rounding/ilog2, and watchdog core.

## Integration points
It binds as platform driver `tqmx86-wdt` with a platform alias. Since there is no stop callback, watchdog core accepts it because `max_hw_heartbeat_ms` is set.

## Risks
Timeouts are rounded up, so the actual timeout may exceed the requested value. The watchdog cannot be stopped once started, matching forced nowayout. The code writes the timeout during probe before user space opens the watchdog, which changes PLD configuration early.

## Test/build signals
Build should cover I/O resource mapping and watchdog registration without `.stop`. Runtime tests should cover missing resource, timeout rounding at 1/2/4096, invalid timeout fallback, and start command programming.
