# Research: sources/linux/drivers/gpu/drm/msm/hdmi/hdmi_bridge.c

## Purpose

This file implements the DRM bridge for the MSM HDMI controller. It handles bridge power sequencing, mode timing register programming, EDID reads, hotplug notification, HDMI infoframe register writes/clears, TMDS clock validation, and registration of HDMI audio/infoframe bridge operations.

## Important APIs/Data Structures

- `msm_hdmi_power_on()` resumes runtime PM and programs/enables the optional external pixel clock.
- `power_off()` delays for a final frame interval, disables the optional pixel clock, and drops runtime PM.
- `msm_hdmi_bridge_clear_*_infoframe()` and `msm_hdmi_bridge_write_*_infoframe()` program AVI, audio, SPD, and vendor HDMI infoframes into hardware-specific registers.
- `msm_hdmi_bridge_atomic_pre_enable()` performs modeset power-up, timing programming, audio/infoframe updates, PHY power-up, core enable, and optional HDCP enable.
- `msm_hdmi_bridge_atomic_post_disable()` performs HDCP off, core/PHY/video power-down, audio update, and PHY resource disable.
- `msm_hdmi_set_timings()` converts `drm_display_mode` totals/sync positions/flags into HDMI timing registers.
- `msm_hdmi_bridge_edid_read()` temporarily enables the HDMI core while reading EDID over DDC.
- `msm_hdmi_bridge_tmds_char_rate_valid()` validates requested TMDS rate against KMS pixel-clock rounding or optional `extp` clock rounding.
- `msm_hdmi_bridge_init()` allocates/adds/attaches the bridge and advertises HPD, detect, HDMI, audio, and EDID ops.

## Control Flow

Atomic pre-enable finds the connector and adjusted mode from atomic state, stores the connector HDMI TMDS char rate as `pixclock`, writes timings, and under `state_mutex` enables PHY resources, runtime PM, and external clock if the block was off. It then updates audio if the sink is HDMI, writes DRM-managed infoframes, powers up the PHY for the pixel clock, enables the HDMI core, and starts HDCP if present. Post-disable stops HDCP, keeps the core minimally enabled when HPD remains enabled, powers down the PHY, disables video power, refreshes audio state, and releases PHY resources.

Infoframe writers validate expected packed lengths, clear the previous frame, repack HDMI helper buffers into the controller's register layout, and set send/continuous/update bits plus line numbers. EDID read saves and restores `REG_HDMI_CTRL` around the DDC read. Hotplug work calls `drm_bridge_hpd_notify()` with fresh detect status.

## Dependencies

The file depends on DRM bridge, EDID, and HDMI helper APIs; Linux delay and clock/runtime-PM APIs; MSM KMS pixel-clock rounding; HDMI register macros; and audio/HPD/PHY/HDCP helpers declared in `hdmi.h`.

## Integration Points

`hdmi.c` calls `msm_hdmi_bridge_init()` during modeset init. The bridge links the HDMI block to the DRM encoder and optional downstream bridge, exposes DDC and HPD to DRM, delegates audio callbacks to `hdmi_audio.c`, and coordinates PHY power functions from the HDMI PHY layer. IRQ-driven HPD handling queues the bridge hotplug work through fields initialized here.

## Risks

Power sequencing spans runtime PM, optional external clocks, PHY resources, core mode bits, audio, infoframes, and HDCP; wrong ordering can leave audio packets or HDCP active during shutdown. Infoframe packing is controller-specific and length-sensitive. `msm_hdmi_bridge_edid_read()` temporarily enables the HDMI core and must restore prior control state. TMDS validation depends on either KMS `round_pixclk()` or `extp` clock rounding matching the eventual programmed rate.

## Test/Build Signals

Build coverage requires DRM bridge HDMI ops and HDMI state helpers. Runtime validation includes EDID reads, HPD enable/disable and notifications, modeset pre-enable/post-disable cycles, timing registers for progressive and interlaced modes, infoframe write/clear paths for AVI/audio/SPD/vendor frames, TMDS rate rejection when clocks cannot match exactly, audio prepare/shutdown callbacks, and HDCP sequencing when enabled.
