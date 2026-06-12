# Research: sources/linux/drivers/gpu/drm/i915/display/intel_audio.c

## Purpose

`intel_audio.c` implements the i915 display side of HDMI/DisplayPort audio. It programs platform-specific display audio registers during modeset enable/disable, captures and exposes ELD data, maintains the audio state per transcoder, and binds the graphics driver to the HDA audio driver through the DRM audio component framework. It also handles audio-related CDCLK constraints and newer timestamp/CDCLK programming.

## Important APIs and Data Structures

- `struct intel_audio_funcs` is the local dispatch table for platform-specific codec operations: enable, disable, and readout.
- `struct hdmi_aud_ncts` plus the `hdmi_aud_ncts_*bpp` tables provide HDMI N values for selected sample rates, TMDS clocks, and color depths.
- `struct ibx_audio_regs` selects the right IBX/CPT/VLV register set for pipe-based audio programming.
- `struct aud_ts_cdclk_m_n` carries the M/N values programmed into `AUD_TS_CDCLK_*` on display version 13+.
- Exported entry points include `intel_audio_compute_config()`, `intel_audio_codec_enable()`, `intel_audio_codec_disable()`, `intel_audio_codec_get_config()`, `intel_audio_hooks_init()`, `intel_audio_cdclk_change_pre/post()`, `intel_audio_min_cdclk()`, `intel_audio_init()`, `intel_audio_register()`, and `intel_audio_deinit()`.
- `intel_audio_component_ops` exposes get/put power, codec wake override, CDCLK query, sample-rate sync, and ELD retrieval to the HDA side.

## Control Flow

Audio setup begins with `intel_audio_hooks_init()`, which selects G4X, IBX/PCH/VLV, or HSW+ hooks based on platform flags. Modeset computation calls `intel_audio_compute_config()` to copy connector ELD into the CRTC state and patch the AV sync delay byte. During modeset enable, `intel_audio_codec_enable()` checks `has_audio`, invokes the selected hardware hook, stores the active encoder and ELD in `display->audio.state[cpu_transcoder]`, and notifies either the bound HDA component or LPE audio bridge. Disable performs the reverse sequence, invalidating hardware state first and then clearing the cached ELD.

The platform hooks differ by generation. G4X directly writes the hardware ELD buffer and toggles `G4X_ELD_VALID`. IBX/CPT/VLV chooses pipe-specific registers, invalidates `IBX_ELD_VALID(port)`, and programs timestamp/N selection. HSW+ uses transcoder registers, updates HDMI/DP audio config, handles DP 2.0 SDP split, applies DSC/hblank workarounds, and uses the component bridge rather than a hardware ELD buffer for ELD transfer.

Audio component binding happens through Linux component framework callbacks. On bind, i915 installs `intel_audio_component_ops` into the `i915_audio_component` supplied by the audio driver. Runtime callbacks take display power references, update `AUD_FREQ_CNTRL`, force GLK CDCLK when required, and synchronize HDMI N programming after audio sample-rate changes.

## Dependencies

This file depends on DRM ELD/EDID helpers, DRM fixed-point formatting, Linux component framework, and i915 display internals: atomic state, CDCLK state, CRTC helpers, display engine MMIO helpers, display workarounds, and LPE audio. Register definitions come from `intel_audio_regs.h`. It assumes the display core owns `display->audio.mutex`, `display->audio.state[]`, `display->audio.component`, `display->cdclk`, and platform/runtime feature flags.

## Integration Points

- Modeset code calls the codec enable/disable/get-config APIs around transcoder and port state transitions.
- Atomic CDCLK code can call `intel_audio_min_cdclk()` and the CDCLK pre/post hooks.
- The HDA driver binds through `I915_COMPONENT_AUDIO` and calls the exported component ops to fetch ELD, request power, and update sample rate.
- LPE audio is initialized first in `intel_audio_init()`; if absent, the HDA component path is initialized and later registered.
- Workaround code is integrated through `intel_display_wa()` checks for audio/DSC-related hardware errata.

## Risks

The most sensitive ordering is hardware enable/disable around vblank waits and ELD valid bits; changing it can cause audio detection failures or stale ELD notifications. The sample-rate synchronization path uses the legacy `encoder->base.crtc` and `crtc->config` pointers, so lifetime or locking changes elsewhere can affect it. The HDMI N/CTS tables only cover selected deep-color clocks and fall back to automatic N when no match exists. Power reference accounting must stay balanced across component callbacks; unbind explicitly logs a nonzero audio power refcount. Several generation-specific workarounds depend on exact display version and platform predicates.

## Test and Build Signals

Build coverage should include configurations with i915 display and `drm/intel/i915_component.h` available. Runtime signals are DRM KMS debug messages for pixel clock audio config, ELD size, component binding failures, CDCLK M/N programming, and invalid port/transcoder lookups. Useful test surfaces include HDMI and DP audio plug/unplug, DP MST audio ELD retrieval, sample-rate changes through HDA, LPE fallback platforms, display version 13+ CDCLK changes, GLK CDCLK forcing, and DSC 4K DP audio paths.
