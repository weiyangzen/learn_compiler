# Research: sources/linux/drivers/watchdog/da9055_wdt.c

## Purpose
This file implements the watchdog for Dialog DA9055 PMICs. It exposes discrete PMIC watchdog timeouts through the watchdog core and performs watchdog refresh through the parent register interface.

## Important APIs/data structures
`struct da9055_wdt_data` embeds `struct watchdog_device` and stores the parent `struct da9055`. `da9055_wdt_maps` maps zero and supported second values to `TWDSCALE` selector values. `da9055_wdt_ops` provides start, stop, ping, and set_timeout.

## Control flow
Probe allocates state, initializes the embedded watchdog, applies nowayout, stores driver data, proactively stops the watchdog by setting timeout zero, and registers the device. Set_timeout searches the selector map and updates `DA9055_REG_CONTROL_B`. Start sets the configured timeout. Stop sets selector zero. Ping waits the minimum watchdog window and sets the watchdog bit in `DA9055_REG_CONTROL_E`.

## Dependencies
The driver depends on DA9055 MFD core/register APIs, platform devices, watchdog core, delay helpers, and module parameter handling.

## Integration points
It binds as platform driver `da9055-watchdog` under the DA9055 MFD. The driver uses watchdog core for `/dev/watchdog` behavior but does not use `watchdog_init_timeout`, so only the built-in default is used unless changed later through ioctl.

## Risks
Only exact mapped timeouts are accepted. The ping path always blocks for `DA9055_TWDMIN` milliseconds, which is simple but can be costly. Probe stops any active watchdog, so bootloader-enabled watchdog handoff is not preserved.

## Test/build signals
Build requires DA9055 headers and watchdog core. Runtime testing should cover all mapped timeout values including zero, ping delay behavior, stop-on-probe behavior, and registration under the MFD parent.
