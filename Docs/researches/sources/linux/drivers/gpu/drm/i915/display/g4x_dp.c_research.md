# Research: sources/linux/drivers/gpu/drm/i915/display/g4x_dp.c

## Purpose
This file implements DisplayPort and eDP encoder support for G4x, Ironlake/Sandy/Ivy split display generations, Valleyview, and Cherryview. It programs legacy DP registers, selects DPLL parameters, sequences eDP panel power and PLLs, drives link training callbacks, manages audio, handles hotplug/link checks, and allocates the encoder/connector objects.

## Important APIs and Data Structures
- `bool g4x_dp_init(struct intel_display *display, i915_reg_t output_reg, enum port port)` allocates and initializes an `intel_digital_port`, `intel_encoder`, and DP connector.
- `bool g4x_dp_port_enabled(...)` reads a DP register and resolves the active pipe, including CPT `TRANS_DP_CTL` handling.
- `const struct dpll *vlv_get_dpll(...)` returns the first VLV/CHV DPLL table entry used by other display code.
- DPLL tables `g4x_dpll`, `pch_dpll`, `vlv_dpll`, and `chv_dpll` provide hard-coded 162 MHz and 270 MHz link-clock settings.
- Encoder hooks assigned in `g4x_dp_init()` include compute/get config, pre-enable/enable/disable/post-disable, PLL hooks, signal-level programming, audio hooks, hotplug, suspend, shutdown, and reset.
- Link training helpers are split between CPT-style and G4x-style DP training pattern encodings.

## Control Flow
- `g4x_dp_compute_config()` marks PCH encoders when needed, delegates mode calculation to `intel_dp_compute_config()`, then maps the selected port clock to a platform DPLL entry.
- `intel_dp_prepare()` builds the cached `intel_dp->DP` register image from link rate, lane count, sync polarity, enhanced framing, limited range, pipe select, and platform-specific register layout.
- Pre-enable paths differ by platform: G4x/ILK prepare and optionally enable the port A eDP PLL; VLV/CHV prepare PLL/PHY earlier and enable the DP port in their pre-enable stage.
- `intel_enable_dp()` asserts the port is off, enables VLV/CHV PPS port state if needed, writes the port enable sequence, powers the sink to D0, configures protocol converter/PCON features, then starts and stops DP link training.
- Disable paths turn off eDP backlight/panel power through `intel_disable_dp()` and later drop the link with `intel_dp_link_down()`. G4x port A also disables the eDP PLL; CHV asserts lane soft reset.
- `intel_dp_get_config()` reads the hardware register state back into `intel_crtc_state`, including output type, audio, framing, sync flags, lane count, M/N values, port clock, limited range, and audio codec state.
- `intel_dp_hotplug()` delegates generic encoder hotplug, runs DP link-state checks, and requests retry on unchanged first hotplug events.
- `g4x_dp_init()` validates the port, looks up VBT data, allocates objects, initializes the DRM encoder, assigns platform-specific callbacks, initializes AUX, and then initializes the DP connector.

## Dependencies
- Depends on the broader i915 DP stack: `intel_dp`, AUX, link training, panel power sequencing, DP tests, backlight, audio, hotplug, and encoder helpers.
- Uses MMIO access wrappers from `intel_de.h` and register definitions from `intel_display_regs.h`.
- Uses DPIO/PHY helpers for VLV/CHV signal levels and lane control.
- Uses PCH display helpers for M/N readout and split-display DP state.
- Relies on DRM logging and Linux string helpers.

## Integration Points
- Registered encoder callbacks integrate with atomic modeset sequencing, suspend/resume, shutdown, and hotplug handling.
- DP AUX and connector initialization are delegated to `intel_dp_init_connector()` after `dig_port->aux_ch` selection.
- Audio hooks bridge DP port audio enable bits with `intel_audio_codec_enable()` and disable.
- Link-training callbacks are installed into `dig_port->dp` for generic DP training code to call.
- `g4x_dp_port_enabled()` is part of public readout support via `g4x_dp.h`.

## Risks
- DP register layout changes across G4x, IBX/CPT PCH, SNB/IVB CPU eDP, VLV, and CHV make pipe selection and training bit programming easy to regress.
- eDP PLL sequencing has strict assertions and delay requirements; incorrect ordering can break port A panels.
- VLV/CHV require a two-step port enable and platform PHY programming; bypassing that sequence can make link training fail.
- The IBX post-disable workaround temporarily enables another pipe/port selection and suppresses underrun reporting, which is fragile but required for old hardware.
- Signal-level tables encode hardware-specific voltage/pre-emphasis values; wrong train-set mapping causes link training instability.
- Hotplug live-state paths differ between GMCH, CPU, and PCH interrupts and may produce false link retries.

## Test and Build Signals
- Build signal is successful i915 display compilation with DP support enabled.
- Runtime debug logs cover DPLL/eDP PLL changes, signal levels, missing VBT child devices, and missing DP pipe selection.
- Hardware validation should cover DP and eDP modesets on G4x, ILK/SNB/IVB, VLV, and CHV where available.
- Key smoke tests include link training at 162/270 MHz, suspend/resume reset, HPD unplug/replug, audio enable/disable, panel power sequencing, and fastset readout comparison.
