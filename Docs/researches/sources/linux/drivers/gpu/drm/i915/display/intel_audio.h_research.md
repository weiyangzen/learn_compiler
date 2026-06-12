# Research: sources/linux/drivers/gpu/drm/i915/display/intel_audio.h

## Purpose

`intel_audio.h` is the public display-audio interface for the i915 display subsystem. It declares the functions used by modeset, CDCLK, initialization, and teardown code to coordinate HDMI/DisplayPort audio without exposing implementation details from `intel_audio.c`.

## Important APIs and Data Structures

- `intel_audio_hooks_init()` installs platform-specific audio operation hooks in `struct intel_display`.
- `intel_audio_compute_config()` copies connector ELD into an `intel_crtc_state` and decides whether audio can be enabled.
- `intel_audio_codec_enable()` and `intel_audio_codec_disable()` are called during modeset transitions after or before the relevant transcoder/port sequencing.
- `intel_audio_codec_get_config()` reads active audio state into a CRTC state during hardware state readout.
- `intel_audio_cdclk_change_pre()` and `intel_audio_cdclk_change_post()` bracket CDCLK changes for audio timestamp programming.
- `intel_audio_min_cdclk()` reports the minimum CDCLK required by an audio-enabled CRTC state.
- `intel_audio_init()`, `intel_audio_register()`, and `intel_audio_deinit()` manage LPE/component audio setup.

The header uses forward declarations for `drm_connector_state`, `intel_crtc_state`, `intel_display`, and `intel_encoder`, keeping consumers decoupled from the full type definitions.

## Control Flow

The expected lifecycle is hook initialization early in display setup, configuration computation during atomic check, codec enable/disable during modeset commits, optional get-config during state readout, CDCLK pre/post calls around clock changes, and init/register/deinit during driver lifetime. The header does not define ordering itself, but its API names reflect the required sequencing enforced by callers and `intel_audio.c`.

## Dependencies

The only included external header is `<linux/types.h>`. Consumers must include the full definitions of the forward-declared DRM/i915 structures when dereferencing them. The implementation depends on `intel_audio_regs.h`, display MMIO helpers, CDCLK infrastructure, and the audio component framework, but those are intentionally hidden from this header.

## Integration Points

This header is included by display modeset code, display initialization code, and any CDCLK code that needs to account for active audio. It is also the stable internal contract for platform hook setup and audio component registration.

## Risks

Because this header exposes only function declarations, the main risk is API misuse: callers must honor the modeset sequencing requirements and pass states whose connector ELD, CRTC, and encoder fields are valid. Changing these prototypes has broad display-driver impact because the functions are used across initialization, atomic check/commit, and teardown paths.

## Test and Build Signals

Successful build signal is compilation of all display objects that include this header without needing implementation-private audio definitions. Runtime validation comes from the corresponding `intel_audio.c` behavior: HDMI/DP audio enablement, state readout, CDCLK transitions, and driver unload without component cleanup warnings.
