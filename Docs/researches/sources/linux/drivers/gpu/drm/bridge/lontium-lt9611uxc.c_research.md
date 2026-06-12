# Research: sources/linux/drivers/gpu/drm/bridge/lontium-lt9611uxc.c

## Purpose
This file implements the Lontium LT9611UXC MIPI DSI to HDMI bridge. Unlike `lontium-lt9611.c`, much of the HDMI behavior is firmware-driven: the driver focuses on reset/power, fixed-mode validation, timing register setup, HPD/EDID synchronization, DSI host attachment, minimal HDMI audio hooks, and firmware update/status through sysfs.

## Important APIs/Data Structures
- `struct lt9611uxc` holds bridge state, downstream bridge, regmap, OCM lock, EDID wait queue, HPD work item, DSI nodes/devices, GPIOs, regulators, I2C client, HPD/EDID flags, connection state, and firmware version.
- `struct lt9611uxc_mode` lists the fixed supported modes checked by `lt9611uxc_bridge_mode_valid()`.
- `lt9611uxc_lock()` and `lt9611uxc_unlock()` stop/start the on-chip MCU around register access through register `0x80ee`.
- Firmware update uses `lt9611uxc_firmware_update()`, page write/read helpers, and `MODULE_FIRMWARE("lt9611uxc_fw.bin")`.
- `lt9611uxc_bridge_funcs` implements attach, mode validation, mode set, detect, EDID read, HPD notify, and HDMI audio prepare/shutdown.

## Control Flow
Probe initializes state and regmap, parses primary and optional secondary DSI input nodes plus output bridge, acquires GPIOs and regulators, asserts 5V, enables supplies, resets the chip, reads chip revision, reads firmware version, forces a firmware update if version is zero, enables HPD only for firmware version 0x40 or newer, initializes wait/work structures, requests IRQ, registers an HDMI-A bridge, and attaches primary and optional secondary DSI devices.

Mode set locks OCM access, writes timing registers from the selected mode, and unlocks. IRQ handling locks OCM, reads interrupt and HPD status, wakes EDID waiters on EDID-ready, schedules HPD work on connection changes, and clears interrupts. EDID read waits up to 500 ms for `edid_read`, then reads up to two 128-byte blocks through a no-increment regmap read. HPD notify refreshes connector EDID on connect and sends HDMI audio plug notifications.

## Dependencies
- Kernel subsystems: I2C/regmap, firmware loader, mutex/workqueue/waitqueue, IRQ, GPIO, regulators, MIPI DSI, DRM bridge/EDID helpers, and DRM HDMI audio helper.
- Device tree requires primary DSI on port 0, optional secondary DSI on port 1, and output bridge on port 2.
- Sysfs attribute `lt9611uxc_firmware` is read/write for firmware version and update trigger.
- Kconfig symbol is `CONFIG_DRM_LONTIUM_LT9611UXC`; Makefile target is `lontium-lt9611uxc.o`.

## Integration Points
- Upstream DSI hosts attach as RGB888 4-lane video devices.
- Downstream bridge is attached by `lt9611uxc_bridge_attach()`.
- Bridge HDMI audio callbacks advertise two I2S playback channels and DAI port 2.
- HPD support depends on firmware version and feeds `drm_bridge_hpd_notify()` from a work item rather than directly in IRQ context.

## Risks
- The firmware verification logic appears inverted: `memcmp(readbuf, fw->data, fw->size) == 0` is treated as failure, while mismatch is reported as success.
- EDID reads depend on an IRQ-driven `edid_read` flag and can timeout even if a sink is connected but no ready interrupt arrives.
- Only the fixed mode table is accepted; valid HDMI modes outside the table are rejected.
- Register access requires stopping the on-chip MCU; missing lock coverage would be hazardous.
- Firmware erase/write has long sleeps and no detailed per-page error propagation from many regmap operations.

## Test/Build Signals
- Build with `CONFIG_DRM_LONTIUM_LT9611UXC`, firmware loader, MIPI DSI, DRM bridge, DRM HDMI audio helper, I2C/regmap, GPIO, regulators, IRQ, and workqueue support.
- Probe tests should cover firmware version zero update flow, old firmware without HPD, modern firmware with HPD, absent secondary DSI, and output bridge deferral.
- Runtime tests should exercise all fixed modes, EDID wait/timeout, HPD connect/disconnect work, sysfs firmware show/store, and HDMI audio plug notifications.
