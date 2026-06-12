# Research: sources/linux/drivers/gpu/drm/panel/panel-jdi-lpm102a188a.c

## Purpose

This file implements a DRM MIPI-DSI panel driver for the JDI LPM102A188A command-mode panel, adapted for a dual-DSI-link left/right split display. It manages two DSI devices, panel regulators, reset/enable GPIOs, backlight sequencing, DCS setup on both links, and fixed 2560x1800 mode exposure.

## Important APIs and Data Structures

- `struct jdi_panel` stores the DRM panel, primary and secondary DSI links, `power` and `ddi` regulators, backlight, enable/reset GPIOs, and fixed mode pointer.
- `MCS_CMD_ACS_PROT` and `MCS_PWR_CTRL_FUNC` constants describe manufacturer command writes used to adjust DCDC VGH/VGL divide ratios.
- `jdi_wait_frames()` converts a frame count to a millisecond delay based on the fixed mode refresh rate.
- `jdi_setup_symmetrical_split()` programs both DSI links with half-width column ranges and full-height page ranges using `mipi_dsi_dual()`.
- `jdi_write_dcdc_registers()` unlocks manufacturer command access and writes power-control parameters to both links.
- `jdi_panel_prepare()` sequences backlight off, low-power DSI mode, regulators, GPIOs, dual-link address/tear/pixel-format setup, sleep-out, DCDC writes, display-on, and exits low-power mode.
- `jdi_panel_unprepare()` sends display-off and sleep-in to each link, then powers down GPIOs and regulators.
- `jdi_panel_dsi_probe()` discovers the secondary link through the `link2` phandle and registers the DRM panel only on the primary link.

## Control Flow

Each DSI endpoint probes through the same driver. Probe configures DSI lanes/format/mode flags and tries to parse `link2`. When a secondary link is found, the primary allocates and registers the DRM panel, stores both links, and acquires resources. A DSI endpoint without a `link2` relationship attaches as the secondary but does not own a panel object.

Prepare disables the backlight and waits three frames, enables both links for low-power commands, enables `power` then `ddi`, asserts enable and deasserts reset, configures symmetrical split addressing, tear scanline, tear-on, 24-bit pixel format, exits sleep mode on both links, writes DCDC settings, waits 150 ms, sends display-on on both links, and clears low-power mode. Enable waits three frames and enables the backlight. Disable turns off backlight and waits two frames. Unprepare sends display-off and sleep-in to both links, resets the panel, disables GPIOs and regulators, and observes fixed delays.

## Dependencies

The driver depends on dual-link MIPI DSI helpers, DRM panel/mode helpers, regulator and GPIO consumer APIs, backlight helpers, OF phandle parsing, and DCS command helpers. It requires both DSI links to be represented as devices and the primary node to reference the secondary through `link2`.

## Integration Points

- OF compatible string is `jdi,lpm102a188a`.
- Device tree must provide `power`, `ddi`, `reset`, `enable`, a backlight reference, and a `link2` phandle on the primary DSI node.
- The DSI host and bridge stack must support the left/right split implied by programming each link for half of the 2560-pixel width.
- DRM connector mode probing reports one 2560x1800 mode with 211 mm by 148 mm dimensions and 8 bpc.

## Risks

Dual-link ownership is the main integration risk. Only the primary link has driver data for the panel; remove and shutdown paths must tolerate the secondary link having no panel object. If `link2` probing order changes, the primary can return `-EPROBE_DEFER` until the secondary DSI device exists.

The driver explicitly supports only left-right split, not even-odd split. The comment notes that supporting another split would require communicating configuration to the DSI host. DCDC register writes are manufacturer-specific and intended to reduce noise interaction with the backlight controller, so changes need hardware validation.

## Test and Build Signals

Build signal is successful compilation with dual-link MIPI DSI helper support and backlight/regulator APIs. Static review should check `link2` reference handling, `put_device()` balancing, and remove behavior for primary versus secondary links.

Runtime validation should include probe ordering with deferred secondary link discovery, successful attachment of both DSI links, correct half-width addressing, one exposed 2560x1800 mode, backlight delay behavior, and suspend/resume through disable/unprepare/prepare/enable. Hardware tests should watch for split-screen alignment, tearing, random pixels before backlight enable, and DCDC/backlight noise.
