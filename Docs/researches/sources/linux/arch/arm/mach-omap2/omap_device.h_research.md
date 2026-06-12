# Research: sources/linux/arch/arm/mach-omap2/omap_device.h

## Purpose
Declares the `omap_device` wrapper structure and its driver-facing helper APIs for OMAP hwmod-backed platform devices.

## Important APIs/Data Structures
- State constants:
- `OMAP_DEVICE_STATE_UNKNOWN`
- `OMAP_DEVICE_STATE_ENABLED`
- `OMAP_DEVICE_STATE_IDLE`
- `OMAP_DEVICE_STATE_SHUTDOWN`
- Flag constant `OMAP_DEVICE_SUSPENDED`
- `struct omap_device` with `pdev`, `hwmods`, `_driver_status`, `hwmods_cnt`, `_state`, and `flags`.
- API prototypes:
- `omap_device_enable()`
- `omap_device_idle()`
- `omap_device_assert_hardreset()`
- `omap_device_deassert_hardreset()`
- Inline `to_omap_device()`

## Control Flow
Header only. It defines the control structure populated by `omap_device.c` and the public entry points drivers or platform code use to operate on it.

## Dependencies
- Linux kernel/platform-device types.
- OMAP hwmod type definitions from `omap_hwmod.h`.

## Integration Points
- Included by peripheral support files such as `mcbsp.c` and `msdi.c`, and by any code that wants to retrieve `pdev->archdata.od`.
- The `_driver_status` field mirrors platform-bus notifier events managed in `omap_device.c`.

## Risks
- Internal-use underscore-prefixed fields are exposed structurally, so external code could couple itself to implementation details.
- The state/flag model is compact and not strongly typed, making invalid state transitions possible if helpers are bypassed.

## Test/Build Signals
- Header-only.
- Indirect validation comes from successful compilation of `omap_device.c` and users of `to_omap_device()`.
