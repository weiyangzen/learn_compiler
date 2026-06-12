# Research: sources/linux/drivers/gpu/drm/panel/panel-jdi-fhd-r63452.c

## Purpose

This file implements a DRM MIPI-DSI panel driver for the JDI FHD R63452 command-mode panel. It performs reset sequencing, sends generated vendor and DCS initialization commands, exposes a fixed 1080x1920 mode, and attaches as a four-lane RGB888 DSI panel.

## Important APIs and Data Structures

- `struct jdi_fhd_r63452` stores the `drm_panel`, DSI device, and reset GPIO.
- `jdi_fhd_r63452_reset()` toggles the reset GPIO with the panel-specific low/high/low timing.
- `jdi_fhd_r63452_on()` enables low-power DSI command mode, sends vendor generic writes and DCS setup commands, configures tear, address mode, pixel format, column/page address, brightness, control display, power save, and display-on/sleep-out sequencing.
- `jdi_fhd_r63452_off()` clears low-power mode, sends shutdown vendor writes, display-off, sleep-in, and waits.
- `jdi_fhd_r63452_prepare()` resets then calls the on-sequence, asserting reset if initialization fails.
- `jdi_fhd_r63452_get_modes()` duplicates the fixed 1080x1920 mode and marks it preferred.
- `jdi_fhd_r63452_probe()` allocates the panel, gets reset GPIO/backlight, sets DSI lanes/format/mode flags, marks `prepare_prev_first`, registers, and attaches.

## Control Flow

Probe prepares software integration: allocate panel, acquire reset GPIO, set DSI driver data, configure 4 lanes, RGB888 format, video burst plus non-continuous clock flags, set `prepare_prev_first`, connect optional backlight, add panel, and attach to the host.

Prepare resets the panel, executes the on-sequence, and returns the accumulated DSI error status. Unprepare sends the off-sequence and asserts reset. Mode probing publishes one preferred 1080x1920 mode with 64 mm by 114 mm dimensions. Remove detaches from the DSI host and removes the panel.

## Dependencies

The driver depends on DRM panel/mode helpers, MIPI DSI multi-context helpers, GPIO consumer APIs, OF matching, and DCS definitions. It does not manage regulators directly; power is expected to be handled outside this driver or by the DSI/backlight integration described in device tree.

## Integration Points

- OF compatible string is `jdi,fhd-r63452`.
- Device tree must provide a `reset` GPIO and can provide a backlight for `drm_panel_of_backlight()`.
- DSI host is configured for 4 lanes, `MIPI_DSI_FMT_RGB888`, `MIPI_DSI_MODE_VIDEO_BURST`, and `MIPI_DSI_CLOCK_NON_CONTINUOUS`.
- DRM exposes a preferred 1080x1920 mode computed for 60 Hz from porch values.

## Risks

The initialization sequence was generated from a downstream device tree, so the vendor command meanings are only partly explicit. Ordering around `set_display_on` before `exit_sleep_mode` is unusual compared with many panel drivers and should not be changed without hardware confirmation.

`jdi_fhd_r63452_off()` returns `void` and ignores accumulated DSI errors, which is deliberate for robust reset on unprepare but means shutdown command failures are not reported. No regulators are handled, so board-level power sequencing must be correct elsewhere.

## Test and Build Signals

Build signal is a successful module build with DRM panel and MIPI DSI support. Static checks should verify the fixed mode clock calculation, GPIO polarity assumptions, and attach/remove paths.

Runtime tests should confirm reset behavior, DSI attach, backlight lookup, preferred 1080x1920 mode, panel prepare before bridge enable due to `prepare_prev_first`, and visual output after repeated prepare/unprepare cycles. DSI logs should be checked for accumulated errors during the on-sequence.
