# Research: sources/linux/drivers/watchdog/rave-sp-wdt.c

## Purpose
This driver exposes the watchdog function of the Zodiac Inflight Innovations RAVE Supervisory Processor MCU through the Linux watchdog core. The watchdog is controlled by sending commands to the parent RAVE SP MFD device rather than by directly touching local watchdog registers.

## Important APIs/Data Structures
- `struct rave_sp_wdt_variant` describes firmware command variants: min/max timeout, `configure()`, and `restart()` callbacks.
- `struct rave_sp_wdt` embeds `struct watchdog_device`, the parent `struct rave_sp *`, selected variant data, and a reboot notifier.
- `rave_sp_wdt_exec()` is the command transport wrapper around `rave_sp_exec()`.
- `rave_sp_wdt_legacy_configure()` and `rave_sp_wdt_rdu_configure()` encode the two supported `RAVE_SP_CMD_SW_WDT` layouts.
- `rave_sp_wdt_legacy_restart()` and `rave_sp_wdt_rdu_restart()` encode reset commands.
- `rave_sp_wdt_ops` supplies `start`, `stop`, `ping`, `set_timeout`, and `restart` operations to watchdog core.

## Control Flow
Probe allocates `struct rave_sp_wdt`, reads OF match data to select the command variant, obtains the parent SP pointer with `dev_get_drvdata(dev->parent)`, initializes `watchdog_device`, and optionally reads an NVMEM cell named `wdt-timeout`. It calls `watchdog_init_timeout()`, sets maximum hardware heartbeat, registers a reboot notifier, proactively starts the watchdog, and finally registers the device with watchdog core.

Starting and stopping call the variant-specific configure command. Timeout changes update `wdd->timeout` and reconfigure only if the watchdog is active. Ping sends `RAVE_SP_CMD_PET_WDT`. Restart is split: the reboot notifier sends the MCU reset command during `SYS_DOWN`/`SYS_HALT`, while the watchdog restart callback waits for the MCU's delayed reset and returns `-EIO` if control continues.

## Dependencies
- Parent MFD interface from `linux/mfd/rave-sp.h`, especially `rave_sp_exec()` and command constants.
- Device tree compatibles `zii,rave-sp-watchdog-legacy` and `zii,rave-sp-watchdog`.
- Optional NVMEM cell `wdt-timeout`.
- Linux reboot notifier and watchdog core registration APIs.

## Integration Points
The driver is a platform child of the RAVE SP MFD and depends on parent driver data being initialized. It registers as `/dev/watchdog*` through watchdog core, advertises magic close, keepalive, and timeout setting, and installs a high-priority restart handler via watchdog core plus an explicit reboot notifier for the UART-based reset command.

## Risks
- The watchdog is started during probe because the driver cannot know prior hardware state; failing registration stops it, but successful probe leaves it running under watchdog core management.
- Restart depends on a reboot-notifier command because the actual restart callback may run in atomic context where UART transport is unusable.
- Variant command layouts differ, so incorrect compatible data would produce malformed MCU commands.
- NVMEM timeout is copied with `min(len, sizeof(timeout))`; malformed cell sizes are tolerated but may produce surprising timeout values.

## Test/Build Signals
Build coverage requires `CONFIG_WATCHDOG`, platform-device support, RAVE SP MFD headers, NVMEM consumer support, and OF matching. Runtime smoke tests should verify probe with both compatibles, timeout from DT/NVMEM/module defaults, ping command delivery, magic-close behavior, and reboot/restart sequencing on hardware that exposes the parent RAVE SP transport.
