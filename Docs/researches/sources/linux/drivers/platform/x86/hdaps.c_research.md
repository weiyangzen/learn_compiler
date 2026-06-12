# Research: sources/linux/drivers/platform/x86/hdaps.c

## Purpose

`hdaps.c` implements the IBM/Lenovo ThinkPad Hard Drive Active Protection System driver. It initializes the legacy HDAPS accelerometer behind ISA I/O ports `0x1600-0x162f`, exposes position, variance, temperature, activity, calibration, and axis inversion through sysfs, and registers a polled input device that reports relative tilt from a calibrated rest position.

## Important APIs/Data Structures

- Global device state: `pdev`, `hdaps_idev`, `hdaps_invert`, `km_activity`, `rest_x`, and `rest_y`.
- `hdaps_mtx` serializes raw port access and calibration state.
- Port helpers `__get_latch()`, `__wait_latch()`, `__device_refresh_sync()`, `hdaps_readb_one()`, and `hdaps_read_pair()` implement the timing-sensitive hardware protocol.
- Sysfs attributes include `position`, `variance`, `temp1`, `temp2`, `keyboard_activity`, `mouse_activity`, `calibrate`, and `invert`.
- `hdaps_whitelist` uses DMI matches to restrict loading and optionally set per-model axis inversion.

## Control Flow

Module init checks the DMI whitelist, reserves the ISA I/O port range, registers a platform driver/device, creates the sysfs group, allocates an input device, calibrates rest position, sets up input polling, and registers the input device. Probe calls `hdaps_device_init()`, which performs the documented port-write sequence and waits for fresh data. Polling reads X/Y, subtracts `rest_x/rest_y`, and reports `ABS_X`/`ABS_Y`. Sysfs reads synchronously refresh hardware before returning sensor values. Exit unregisters input, sysfs, platform objects, and the I/O region.

## Dependencies

This file depends on platform devices, the input subsystem, DMI, raw I/O port access, timers/jiffies delays, and mutexes. It is independent of ACPI/WMI and talks directly to the HDAPS hardware protocol.

## Integration Points

The driver integrates with userspace through `/sys/devices/platform/hdaps/*` and through a `hdaps` input device using polled absolute axes. It relies on the platform bus only as a device-model container and uses DMI as the hardware allowlist.

## Risks

The hardware protocol is timing-sensitive and uses magic port sequences; regressions can appear only on old ThinkPad models. `hdaps_invert_store()` recalibrates without taking `hdaps_mtx`, unlike `calibrate_store()`, so concurrent reads can observe transient state. DMI ordering matters because broad model strings can match more-specific variants. The driver assumes successful initialization before sysfs and input use.

## Test/Build Signals

Build coverage requires the platform x86 driver config that includes `hdaps.c`. Runtime signals include successful port reservation, probe log `"device successfully initialized"`, a registered `hdaps` input device, readable sysfs sensor files, and correct cleanup after module unload. Hardware validation needs a whitelisted ThinkPad because init returns `-ENODEV` otherwise.
