# Research: sources/linux/drivers/gpu/drm/i915/display/icl_dsi.c

## Purpose

`icl_dsi.c` implements Gen11+ Intel MIPI DSI encoder, connector, host transfer, PHY, transcoder, panel sequencing, DSC, and atomic modeset integration. It initializes DSI devices from VBT/BIOS data, drives enable/disable sequencing, sends MIPI packets, and exposes frame update support for command-mode panels.

## Important APIs and data structures

- Public entry points: `icl_dsi_init()` and `icl_dsi_frame_update()`.
- DRM/DSI hooks: `gen11_dsi_encoder_funcs`, `gen11_dsi_connector_funcs`, `gen11_dsi_connector_helper_funcs`, and `gen11_dsi_host_ops`.
- Main state objects: `intel_dsi`, `intel_dsi_host`, `intel_encoder`, `intel_connector`, `intel_crtc_state`, `drm_connector_state`, `mipi_dsi_packet`, and `mipi_dsi_device`.
- Key helpers cover credit polling, DSI packet header/payload writes, PLL mapping, DPHY timing setup, DDI buffer control, transcoder timing/configuration, panel VBT sequence execution, DSC config, power-domain tracking, and hardware-state readout.

## Control flow

- `icl_dsi_init()` validates BIOS port data, allocates DSI encoder/connector objects, registers DRM encoder/connector hooks, initializes panel/backlight state, derives single or dual DSI ports, creates per-port MIPI DSI hosts, initializes VBT DSI data, computes DPHY timing registers, and adds connector properties.
- MIPI host transfer calls `gen11_dsi_host_transfer()`, which builds a `mipi_dsi_packet`, writes long-packet payload words first if needed, then writes the command header with LP or pipeline flush control.
- Enable sequencing starts before PLL enable: `gen11_dsi_pre_pll_enable()` waits for panel power cycle, executes power/reset VBT sequences, enables DSI IO power, and programs escape-clock dividers. `gen11_dsi_pre_enable()` maps the PLL, powers lanes, programs PHY/transcoder setup, initializes the panel, writes DSC PPS, and sets timings. `gen11_dsi_enable()` applies workarounds, enables the transcoder, runs display/backlight-on sequences, prepares the panel, and enables vblank.
- Disable sequencing reverses that order: `gen11_dsi_disable()` unprepares panel/backlight, and `gen11_dsi_post_disable()` turns off vblank/transcoder, applies workaround cleanup, powers down the panel, enters ULPS, disables DDI/port/IO power, asserts reset, powers off, and records the off timestamp.
- Mode computation uses `gen11_dsi_compute_config()` for panel fitting, transcoder selection, bpp, DSC attempt, port clock, and command-mode TE flags. Hardware readout uses `gen11_dsi_get_hw_state()` and `gen11_dsi_get_config()`.

## Dependencies

The file depends on DRM MIPI DSI, atomic helper, DSC helper, fixed-point helpers, probe helpers, i915 display register helpers, combo PHY, DDI, DSI VBT, panel/backlight, pfit, DSC, scaler, and universal plane support. Register macros come primarily from `icl_dsi_regs.h` plus combo PHY and generic display register headers.

## Integration points

- The encoder hooks integrate with i915 atomic modeset lifecycle: `pre_pll_enable`, `pre_enable`, `enable`, `disable`, `post_disable`, `compute_config`, `get_config`, `get_hw_state`, `sync_state`, `get_power_domains`, clock hooks, and shutdown.
- MIPI host ops allow panel command sequences and DCS helpers to send commands over the i915 DSI command FIFOs.
- VBT sequence execution (`MIPI_SEQ_*`) is the panel-specific policy layer.
- DSC integrates through `intel_bios_get_dsc_params()`, `intel_dsc_compute_params()`, `intel_dsc_enable_on_crtc()`, and `intel_dsc_dsi_pps_write()`.
- Backlight and panel helpers coordinate with connector state during enable/disable.

## Risks

- Enable/disable order is hardware-sensitive; changing sequence order can leave links unready, DDI buffers active, or panels in the wrong power state.
- Credit polling and packet queue limits protect command FIFO access; bypassing them risks command loss or timeouts.
- Dual-link, command-mode TE, DSC timing adjustment, and platform workarounds interact with transcoder choice and register programming.
- Several checks log errors rather than failing, so invalid timings may be visible only through runtime diagnostics.
- Power-domain references are stored per port and must be released exactly once.

## Test/build signals

- Build coverage requires DSI, DRM MIPI DSI, DSC, panel, and i915 display register paths.
- Runtime signals include `DSI link not ready`, DDI buffer idle timeouts, transcoder enable/disable timeouts, LPTX/ULPS errors, invalid timing logs, and command credit errors.
- Practical validation should cover single-port DSI, dual-link front/back and interleave, video mode, command mode with TE, DSC-enabled panels, suspend/resume hardware readout, and backlight/panel VBT sequence execution.
