# Research: sources/linux/drivers/gpu/drm/vc4/vc4_hdmi.c

## Purpose

This file implements the VC4/VC5/VC6 HDMI platform component for the vc4 DRM driver. It owns HDMI connector and TMDS encoder setup, runtime power management, hotplug detection, EDID mode probing, HDMI infoframe packet RAM programming, SCDC scrambling, color-space conversion, video timing programming, ALSA/HDMI audio integration, optional CEC integration, and SoC-specific variant registration for BCM2835, BCM2711, and BCM2712 HDMI controllers.

## Important APIs/Data Structures

- `struct vc4_hdmi_variant` drives almost all hardware differences. The variants provide register maps, max pixel clocks, lane mappings, callbacks for resource discovery, reset, CSC setup, timing setup, PHY init/disable, channel mapping, hotplug detection, and feature flags such as HDR support or external IRQ controller use.
- `struct vc4_hdmi` is the runtime device state. It embeds `struct vc4_encoder`, `struct drm_connector`, audio state, DDC adapter, register base pointers, debugfs regsets, clocks, reset control, hotplug GPIO, CEC fields, `hw_lock`, `mutex`, saved mode fields, packet RAM state, and SCDC state.
- DRM connector operations are wired through `vc4_hdmi_connector_funcs`, `vc4_hdmi_connector_helper_funcs`, `vc4_hdmi_hdmi_connector_funcs`, and `vc4_hdmi_audio_funcs`.
- Encoder integration is through `vc4_hdmi_encoder_helper_funcs` plus vc4-specific hooks stored in `vc4_hdmi->encoder`: `pre_crtc_configure`, `pre_crtc_enable`, `post_crtc_enable`, `post_crtc_disable`, and `post_crtc_powerdown`.
- Audio integration uses `vc4_hdmi_audio_init()`, `vc4_hdmi_audio_startup()`, `vc4_hdmi_audio_prepare()`, `vc4_hdmi_audio_shutdown()`, `snd_dmaengine_pcm`, ASoC DAI registration, and the DRM HDMI audio helper.
- CEC integration, when `CONFIG_DRM_VC4_HDMI_CEC` is enabled, uses `drmm_connector_hdmi_cec_register()` with enable, log-address, transmit, and interrupt-init callbacks.

## Control Flow

- Platform binding starts in `vc4_hdmi_dev_probe()`, which registers the component. `vc4_hdmi_bind()` allocates `struct vc4_hdmi`, initializes locks and delayed scrambling work, stores the variant, maps resources through the variant callback, obtains DDC, optional HPD GPIO, runtime PM, and then powers the block long enough to initialize encoder, connector, hotplug IRQs, CEC, and audio.
- Runtime resume enables the HSM and audio clocks, rejects a zero HSM clock to avoid a CPU stall on register access, resets the block through the variant hook, initializes the CEC logical address and clock divider, and masks internal CEC interrupts where applicable. Runtime suspend disables audio and HSM clocks.
- Detection enters `vc4_hdmi_connector_detect_ctx()`. It resumes runtime PM, samples HPD either from GPIO or hardware register callback, calls `vc4_hdmi_handle_hotplug()`, and drops PM. Hotplug handling updates DRM HDMI helper state and may call `vc4_hdmi_reset_link()` to force a full CRTC reset when sink SCDC scrambling state does not match the active mode.
- Atomic mode setting saves the adjusted mode, output bpc, and output format in `vc4_hdmi_encoder_atomic_mode_set()`. `vc4_hdmi_encoder_pre_crtc_configure()` resumes the device, sets minimum HSM and pixel clock rates, enables pixel and BVB clocks, initializes the PHY, enables manual scheduler format, and writes variant-specific timings. `pre_crtc_enable()` programs CSC and FIFO mode. `post_crtc_enable()` enables video, waits for HDMI mode activation when needed, enables packet RAM, updates infoframes, recenters the FIFO, and enables SCDC scrambling if required. Disable/powerdown paths clear packet RAM, blank/disable video, turn off scrambling, disable PHY, clocks, and runtime PM.
- Infoframe writes stop the selected packet, write packed bytes into packet RAM, clear the remaining packet slot, set the packet enable bit, and poll for packet start. Clear paths stop packets and poll for idle.
- Audio startup validates HDMI mode, sets `streaming`, resets/flushed MAI, and enables PHY RNG when available. Prepare computes MAI clock dividers, sample-rate format, channel masks/maps, packet config, FIFO thresholds, N/CTS values, and updates the HDMI audio infoframe. Shutdown disables MAI, disables RNG, resets audio, and clears streaming.
- CEC enable programs timing counters from the 40 kHz CEC clock, releases reset, and unmasks CEC interrupts. Transmit writes up to 16 bytes into CEC TX registers and starts transmission. IRQ handlers split bare register work from threaded callbacks that notify the DRM HDMI CEC helper.

## Dependencies

- DRM core and helpers: atomic helpers, connector HDMI helpers, EDID helpers, SCDC helpers, debugfs, probe helper, and simple KMS infrastructure.
- Linux platform facilities: component framework, runtime PM, GPIO descriptors, I2C/OF phandles, clocks, resets, interrupts, and device-managed resource allocation.
- ALSA/ASoC and DMA engine APIs for HDMI audio card, DAI, PCM, jack, and codec integration.
- `vc4_hdmi.h` provides runtime structs and variant declarations; `vc4_hdmi_regs.h` provides register IDs/accessors; `vc4_regs.h` supplies register bitfields; `vc4_drv.h` supplies vc4 DRM objects and generation data.

## Integration Points

- `vc4_kms.c` and `vc4_crtc.c` call the vc4 encoder hooks during atomic commit sequencing.
- `vc4_hdmi_phy.c` supplies the PHY callbacks referenced by the variants in this file.
- `vc4_hvs.c` exposes HDMI 2.0 and 4096x2160 core-clock capability flags that affect mode filtering.
- Device tree compatible strings select the variant through `vc4_hdmi_dt_match`; DT also supplies register ranges, clocks, reset, DDC phandle, optional HPD GPIO, optional DMA, optional interrupts, and optional WiFi coexistence flag.
- Userspace sees this through standard DRM connector properties, EDID/modes, HDMI infoframes, audio devices, CEC devices, hotplug events, and debugfs register dumps.

## Risks

- Register writes require `hw_lock`; many paths also require runtime PM and `drm_dev_enter()`. Missing any of these can race unplug/unbind or access powered-off hardware.
- The main `mutex` protects shared state used by KMS, ALSA, and CEC, but detect/hotplug intentionally avoids it to prevent reentrancy. That makes future shared-state additions risky.
- SCDC scrambling state spans sink I2C state, hardware scrambler state, delayed polling work, and modeset reset behavior. Incorrect sequencing can produce blank displays at high TMDS rates.
- Audio lifetime is delicate because ASoC uses device-managed allocations while the HDMI structure is DRM-managed. The code relies on `drm_dev_enter()` to avoid stale hardware access after removal.
- CEC and HPD IRQ topology differs between older internal IRQ routing and BCM2711/BCM2712 external IRQ controller routing.
- Variant tables encode many hardware assumptions: max clocks, odd-timing constraints, lane mapping, register maps, and PHY callbacks. A wrong variant field can break unrelated-looking paths.

## Test/Build Signals

- Build coverage requires `vc4_hdmi.c`, `vc4_hdmi.h`, `vc4_hdmi_regs.h`, `vc4_hdmi_phy.c`, `vc4_regs.h`, DRM HDMI helper APIs, and ASoC/DMA headers to compile together under the selected Kconfig options.
- Runtime probe signals include successful component bind, DDC acquisition, runtime PM resume, connector creation, debugfs `hdmi_regs`/`hdmi0_regs`/`hdmi1_regs`, optional CEC registration, and optional ALSA card registration.
- Display signals include correct EDID mode enumeration, 4k60 filtering based on HVS firmware clock flags, successful atomic commits across enable/disable, visible infoframe updates, SCDC scrambling for modes above 340 MHz TMDS, and stable HPD events.
- Audio signals include successful PCM device creation when `dmas` exists, `startup` rejecting DVI mode, correct channel maps for VC4 versus VC5/VC6, and audio infoframe updates during playback.
- Failure signals include `Failed to retain HDMI power domain`, `Failed to wait for infoframe`, `Timeout waiting for HDMI_ACTIVE`, missing `ddc`/`dmas`/`interrupts` DT warnings, and CEC transmit/receive size errors.
