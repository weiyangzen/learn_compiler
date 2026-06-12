# Research: sources/linux/drivers/gpu/drm/panel/panel-jadard-jd9365da-h3.c

## Purpose

This file implements a descriptor-driven DRM MIPI-DSI panel driver for panels using the Jadard JD9365DA-H3 controller. It supports several 800x1280-class panels and related variants, plus an Anbernic dual-screen 640x480 display descriptor, by pairing fixed modes with vendor init callbacks and timing flags.

The driver owns panel power sequencing, reset timing, DSI vendor page/register initialization, display-off/sleep shutdown, orientation reporting, and DSI host attachment.

## Important APIs and Data Structures

- `struct jadard_panel_desc` contains a fixed `drm_display_mode`, DSI lanes/format, init callback, optional LP11-before-reset behavior, reset-before-power-off behavior, several millisecond delays, and optional DSI mode flags.
- `struct jadard` stores the `drm_panel`, DSI device, descriptor, orientation, `vdd` and `vccio` regulators, and reset GPIO.
- `JD9365DA_DCS_SWITCH_PAGE` and `jd9365da_switch_page()` implement page selection through DCS command `0xe0`.
- `jadard_enable_standard_cmds()` sends the common command unlock/enable sequence.
- `jadard_prepare()` enables rails, optionally sends a NOP for LP11, performs reset toggles, then calls the descriptor init function.
- `jadard_disable()` sends display-off and sleep-in with descriptor-controlled delays around backlight/display/sleep transitions.
- `jadard_unprepare()` drives reset, optionally toggles it before power-off, and disables regulators.
- Variant init functions include `radxa_display_8hd_ad002_init_cmds()`, `cz101b4001_init_cmds()`, `kingdisplay_kd101ne3_init_cmds()`, `melfas_lmfbx101117480_init_cmds()`, `anbernic_rgds_init_cmds()`, and `taiguan_xti05101_01a_init_cmds()`.

## Control Flow

Probe allocates the panel, stores OF match descriptor data, reads panel orientation, gets `vdd` and `vccio` regulators, gets reset GPIO, sets up optional backlight, registers the DRM panel, configures DSI format, lane count, and either descriptor `mode_flags` or default video burst/sync flags, then attaches to the DSI host.

Prepare enables `vccio` then `vdd`, applies descriptor-specific waits, optionally sends a DSI NOP to put the link into LP11 before reset, toggles reset low/high/low with fixed waits, then runs the vendor init callback. Each init callback switches JD9365DA register pages, sends gamma/source/GIP/power settings, returns to page 0, waits, exits sleep, and sets display on.

Disable waits for optional backlight-off delay, sends display-off, waits for optional display-off-to-sleep delay, sends sleep-in, and waits before reset down. Unprepare asserts reset and disables rails, with an optional reset pulse before `vccio` power-off for some panels.

## Dependencies

The driver depends on DRM panel and mode helpers, MIPI DSI multi-context helpers, OF match data, regulator and GPIO consumer APIs, and DCS command helpers. It assumes a DSI host that supports RGB888 video mode and low-power vendor command writes during initialization.

## Integration Points

- OF compatibles map to descriptors for Anbernic top/bottom displays, Chongzhou CZ101B4001, Kingdisplay KD101NE3-40TI, Melfas LMFBX101117480, Radxa 10HD/8HD displays, and Taiguan XTI05101-01A.
- Device tree must provide `vdd`, `vccio`, and `reset`; optional backlight and orientation are consumed through DRM helpers.
- DSI host configuration uses descriptor `lanes`, RGB888 format, and descriptor/default mode flags.
- `get_modes()` reports the descriptor mode and uses mode `width_mm`/`height_mm` for connector physical size.

## Risks

The file is dominated by long, variant-specific vendor command streams. The same controller page mechanism is reused across panels, but each panel has different gamma, power, and source routing values, so table edits are high risk and difficult to validate without hardware.

`jadard_prepare()` enables `vccio`, then returns immediately if enabling `vdd` fails; that leaves `vccio` enabled on this error path. Similarly, failures after rail enable or LP11 NOP do not consistently unwind regulators. Any changes to the prepare path should address or at least preserve awareness of those cleanup hazards.

Descriptor timing fields are important integration contracts. Panels with `lp11_before_reset`, special reset-before-power-off behavior, or custom mode flags will regress if moved to the default sequencing.

## Test and Build Signals

Build signal is successful compilation with DRM MIPI DSI panel support. Static review should verify compatible-to-descriptor mapping, descriptor mode flags, regulator cleanup paths, and that init callbacks return `dsi_ctx.accum_err`.

Runtime validation should check DSI attach, orientation reporting, correct fixed mode for each compatible, regulator and reset timing, absence of DSI command errors, display-on after prepare, and clean suspend/resume. For Anbernic descriptors, both top and bottom compatible strings should be tested because the init path contains a conditional tied to the panel node.
