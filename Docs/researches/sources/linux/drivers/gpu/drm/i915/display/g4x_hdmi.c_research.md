# Research: sources/linux/drivers/gpu/drm/i915/display/g4x_hdmi.c

## Purpose
This file implements HDMI encoder support for G4x-era and related Intel display platforms, including PCH split generations, Valleyview, and Cherryview. It programs SDVO/HDMI registers, handles HDMI sink and infoframe selection, manages audio, implements platform-specific enable/disable workarounds, performs connector atomic checks, and creates HDMI encoder/connector objects.

## Important APIs and Data Structures
- `bool g4x_hdmi_init(struct intel_display *display, i915_reg_t hdmi_reg, enum port port)` allocates and registers a digital HDMI port and connector.
- `int g4x_hdmi_connector_atomic_check(struct drm_connector *connector, struct drm_atomic_state *state)` extends the generic digital connector check for G4x infoframe/audio constraints.
- Encoder callback functions cover compute config, get config, hardware state, pre-enable, enable, disable, post-disable, PLL hooks, audio enable/disable, hotplug, and shutdown.
- `intel_hdmi_prepare()` builds and writes the SDVO/HDMI register image with encoding, color range, sync polarity, bpc, HDMI/DVI mode, and pipe select.

## Control Flow
- `g4x_hdmi_compute_config()` marks PCH encoders when applicable, decides `has_hdmi_sink`, and delegates final HDMI mode validation/calculation to `intel_hdmi_compute_config()`.
- On G4x, `g4x_compute_has_hdmi_sink()` allows only one HDMI port in the atomic state to transmit infoframes/audio by selecting the first suitable enabled HDMI connector.
- `intel_hdmi_get_config()` reads the HDMI register to recover sync flags, HDMI mode, infoframe state, audio state, limited range, dotclock, lane count, infoframes, and audio codec state.
- Enable sequencing is platform-specific: G4x simply sets `SDVO_ENABLE`; IBX double-writes and toggles for 12bpc pixel repeat; CPT applies the 8bpc-before-12bpc workaround; VLV/CHV perform PHY preparation and signal-level programming before enabling.
- Disable sequencing clears `SDVO_ENABLE`, applies the IBX pipe-A workaround when disabling from pipe B, disables infoframes, and disables dual-mode TMDS output.
- `g4x_hdmi_connector_atomic_check()` ensures all enabled G4x HDMI connectors are pulled into the atomic state when one needs a modeset, so infoframe/audio ownership can be recomputed consistently.
- `g4x_hdmi_init()` validates the port, allocates the digital port and connector, initializes the DRM encoder, assigns callbacks based on platform, configures cloneability and power domains, initializes infoframes, and creates the HDMI connector.

## Dependencies
- Uses i915 atomic, audio, connector, CRTC, DE/MMIO, display power, register, DPIO PHY, encoder, FIFO underrun, HDMI, hotplug, SDVO, and DP dual-mode helpers.
- Uses DRM logging from `<drm/drm_print.h>`.
- Relies on register definitions for SDVO/HDMI control, PCH/CPT pipe controls, and VLV/CHV PHY interactions.

## Integration Points
- Encoder callbacks plug into the DRM atomic modeset lifecycle.
- Connector atomic check integrates with the DRM atomic state builder and affected plane collection.
- Audio enable/disable pairs HDMI register audio presence with `intel_audio_codec_enable()` and disable.
- Infoframe operations are delegated through `dig_port->set_infoframes()` after `intel_infoframe_init()`.
- Dual-mode HDMI adapters are controlled through `intel_dp_dual_mode_set_tmds_output()`.

## Risks
- G4x hardware only supports infoframes/audio on one HDMI port at a time; missing atomic state expansion could leave stale ownership.
- Platform enable workarounds rely on exact write ordering and repeated writes, especially IBX and CPT 12bpc paths.
- HDMI live-state hotplug can be unreliable, so retry behavior depends on EDID-based detection elsewhere.
- Port validity differs across G4x, VLV, CHV, and PCH platforms; incorrect port registration would expose unsupported hardware paths.
- VLV/CHV PHY signal-level values are hard-coded and sensitive to platform assumptions.

## Test and Build Signals
- Build signal is successful i915 display compilation with HDMI support.
- Runtime logs can report missing VBT child devices and connector additions during G4x atomic checks.
- Validation should cover HDMI and DVI sink modes, infoframe/audio selection across multiple G4x HDMI ports, HPD retry behavior, 8bpc/12bpc modes, pixel repeat, and suspend/resume readout.
- Platform smoke tests should include G4x, IBX, CPT, VLV, and CHV enable/disable sequences when hardware is available.
