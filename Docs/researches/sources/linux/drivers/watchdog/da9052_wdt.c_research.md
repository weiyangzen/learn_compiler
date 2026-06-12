# Research: sources/linux/drivers/watchdog/da9052_wdt.c

## Purpose
This file implements the watchdog for Dialog DA9052 PMICs. It maps a small set of discrete PMIC timeout selectors into watchdog-core operations and reports PMIC fault-log bits as boot status.

## Important APIs/data structures
`struct da9052_wdt_data` embeds the watchdog device, points to the parent `struct da9052`, and tracks `jpast` for minimum ping spacing. `da9052_wdt_maps` maps user-visible seconds to `TWDSCALE` register values. Ops include start, stop, ping, and set_timeout.

## Control flow
Probe allocates state from the DA9052 parent, initializes timeout and min hardware heartbeat, applies module parameters, maps fault-log bits into watchdog bootstatus, checks whether firmware already enabled the watchdog, and registers with watchdog core. Setting a timeout disables the watchdog first, waits at least 150 us, then writes the selected scale. Ping delays when needed to satisfy the minimum watchdog window, toggles the watchdog bit, and clears it again.

## Dependencies
The driver depends on the DA9052 MFD API/register definitions, platform devices, watchdog core, delay/jiffies helpers, and reg read/update routines supplied by the parent.

## Integration points
It binds as platform driver `da9052-watchdog`. Fault-log integration reports card reset, overheat, and power-under events through watchdog bootstatus. If hardware is already running, `WDOG_HW_RUNNING` is set for watchdog core handoff.

## Risks
Timeouts outside the discrete map fail. The ping path uses `mdelay(msec)` when elapsed time is below `DA9052_TWDMIN`; the argument appears to be elapsed time rather than remaining delay, so timing should be reviewed carefully. Register update failures propagate to user operations.

## Test/build signals
Build requires DA9052 MFD headers. Runtime tests should cover every supported timeout selector, bootstatus bits from fault logs, firmware-enabled handoff, minimum heartbeat behavior, and start/stop register updates.
