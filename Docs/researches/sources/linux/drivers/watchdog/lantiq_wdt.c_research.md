# Research: sources/linux/drivers/watchdog/lantiq_wdt.c

## Purpose
Lantiq SoC watchdog driver for XRX and Falcon hardware families. It programs protected watchdog control registers, reads bootstatus from reset-controller/syscon registers, and exposes time-left information.

## Important APIs/data structures
- `struct ltq_wdt_priv` contains watchdog_device, base MMIO, clock rate, and hardware callbacks.
- `struct ltq_wdt_hw` provides family-specific bootstatus reader.
- `ltq_wdt_ops` implements start, stop, ping, and get_timeleft.
- Watchdog writes require password fields `LTQ_WDT_CR_PW1/PW2`.

## Control flow
Probe maps MMIO, obtains clock rate, selects match data, calculates timeout limits using divider and 16-bit reload capacity, reads bootstatus via family-specific syscon/regmap lookup, initializes watchdog metadata, and registers. Start writes password, reload, divider, and enable bits. Stop clears enable with password. Ping rewrites the reload value while enabled. Get-timeleft reads the status counter and converts ticks back to seconds.

## Dependencies
Depends on platform MMIO, clock framework, OF match data, regmap/syscon access for reset status, watchdog core, and protected-register password protocol.

## Integration points
Matches Lantiq XRX and Falcon compatible strings. Integrates reset-cause reporting with syscon/reset-controller registers and exposes standard watchdog core ABI.

## Risks
Incorrect password/write sequencing can fail to change watchdog state. Clock/divider conversion controls all timeout values. Bootstatus detection differs by family and depends on external syscon nodes. Stop may not be honored when nowayout is true through watchdog core policy.

## Test/build signals
Build with OF, clk, regmap/syscon, and watchdog support. Runtime testing should verify bootstatus on watchdog reset, start/stop protected writes, ping reload, and time-left conversion.
