# Research: sources/linux/drivers/platform/cznic/turris-omnia-mcu-watchdog.c

## Purpose
This optional feature registers the Turris Omnia MCU watchdog with the Linux watchdog framework.

## Important APIs/Data Structures
`mcu->wdt` is the `struct watchdog_device`. `omnia_wdt_ops` implements start, stop, ping, set-timeout, and get-timeleft. Module parameters `timeout` and `nowayout` override default timeout and stop policy.

## Control Flow
Registration returns when `OMNIA_FEAT_WDT_PING` is absent. Otherwise it fills watchdog metadata, timeout limits, default timeout 120 seconds, applies module timeout, stores driver data, writes the timeout to the MCU in deciseconds, reads current watchdog state, marks `WDOG_HW_RUNNING` if active, applies nowayout, arranges stop-on-reboot, and registers the watchdog.

Start, stop, and ping all write `OMNIA_CMD_SET_WATCHDOG_STATE`. Timeout writes `OMNIA_CMD_SET_WDT_TIMEOUT` in deciseconds. Time-left reads `OMNIA_CMD_GET_WDT_TIMELEFT` and converts deciseconds back to seconds.

## Dependencies
The file depends on watchdog core, module parameters, I2C MCU command helpers, unit conversion constants, and MCU feature bits.

## Integration Points
The base MCU probe calls `omnia_mcu_register_watchdog`. Userspace controls the device through standard watchdog interfaces.

## Risks
The return value from the initial timeout write is ignored before state read. Time-left read errors log and return 0, which may look like imminent expiration. Timeout precision is deciseconds in firmware but seconds in the watchdog API. `nowayout` can make the watchdog impossible to stop once started.

## Test/Build Signals
Build with `CONFIG_TURRIS_OMNIA_MCU_WATCHDOG`. Test feature absence, start/stop/ping commands, timeout conversion and bounds, hardware-running state detection, nowayout behavior, stop-on-reboot, registration failures, and time-left command errors.
