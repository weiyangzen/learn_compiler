# Research: sources/linux/drivers/gpu/drm/radeon/atombios_encoders.c

## Purpose

This file implements AtomBIOS-backed Radeon encoder management. It creates DRM encoders from AtomBIOS object data, selects encoder modes, controls DAC/DVO/LVDS/DIG transmitters, sequences DPMS and mode setup, coordinates backlight and eDP panel power, handles external encoder bridges, manages DIG frontend allocation, and exposes encoder detect hooks.

## Important APIs/Data Structures

- `radeon_add_atom_encoder()` allocates and registers a `struct radeon_encoder`, assigns possible CRTCs, records supported devices and caps, allocates encoder-private state, and attaches helper callbacks.
- `radeon_atom_encoder_init()` runs one-time transmitter initialization for internal digital encoders and initialization for supported external bridge encoders.
- `atombios_get_encoder_mode()` maps connector type, audio policy, DP bridge presence, DP sink type, and digital/analog state into AtomBIOS modes such as CRT, DVI, HDMI, LVDS, DP, and DP audio.
- `atombios_dig_encoder_setup()` and `atombios_dig_transmitter_setup()` marshal DIG encoder/transmitter AtomBIOS commands across table revisions and hardware generations.
- `radeon_atom_encoder_dpms()` dispatches DPMS sequencing by encoder object type and integrates HDMI/DP audio DPMS.
- `radeon_atom_pick_dig_encoder()` and `radeon_atom_release_dig_encoder()` allocate and release DIG frontend indices in `rdev->mode_info.active_encoders`.
- Encoder-private data includes `struct radeon_encoder_atom_dig` for digital links, backlight state, DIG index, panel mode, link selection, coherent mode, and AFMT; and `struct radeon_encoder_atom_dac` for analog TV standard state.

## Control Flow

- Encoder creation starts in `radeon_add_atom_encoder()`. If an encoder enum already exists, its supported device mask is extended. Otherwise a new DRM encoder is initialized as LVDS, TMDS, DAC, TVDAC, or external bridge, with either digital or DAC helper callbacks.
- Mode fixup runs through `radeon_atom_mode_fixup()`. It sets the active device routing, normalizes CRTC timing details, applies panel or TV native timing fixups, and for DCE3+ digital outputs asks DP code to select link configuration.
- Prepare flow in `radeon_atom_encoder_prepare()` allocates a DIG frontend for digital outputs, locks output routing, selects router clock/data ports, powers eDP panels for modeset, writes CRTC source routing through AtomBIOS, and programs the FMT block for the hardware generation.
- Mode set stores the adjusted pixel clock, powers the encoder off before programming, sets YUV state for AVIVO TV/CV, enables the relevant analog or digital encoder table, applies quirks, and configures HDMI/DP audio mode state.
- Commit calls DPMS on and unlocks the output. Disable powers off the encoder, disables the relevant AtomBIOS encoder tables, releases the DIG frontend, and clears active-device state when appropriate.
- Digital DPMS on sequences DIG encoder setup, panel-mode setup, optional external bridge setup, eDP power on, transmitter enable, DisplayPort link training, DP video on, backlight on, and external encoder enable. DPMS off reverses audio/video, bridge, backlight, sink power, transmitter, and eDP panel state.
- Backlight init registers a Linux backlight device only when AtomBIOS reports GPU-controlled backlight, native ACPI backlight should be used, and platform quirks do not exclude registration.

## Dependencies

- Linux backlight, DMI, PCI, and ACPI video helpers.
- DRM helper APIs from `drm_crtc_helper.h`, `drm_edid.h`, `drm_file.h`, and `drm_modeset_helper_vtables.h`.
- Radeon headers `radeon.h`, `radeon_atombios.h`, `radeon_asic.h`, and `radeon_audio.h` provide object metadata, helper callbacks, hardware-generation checks, audio policy, router helpers, HDMI helpers, and register access.
- AtomBIOS command tables include DAC, TV, DVO, LVDS, TMDS, DIGx encoder, UNIPHY/LVTMA transmitter, external encoder, output control, CRTC source, YUV, load detection, and LCD backlight actions.
- DisplayPort routines from `atombios_dp.c` are used for link configuration, panel-mode detection, link training, and sink power control.

## Integration Points

- The file sits between connector discovery and CRTC programming. It determines which device is active, selects encoder mode, then CRTC code consumes that mode and routing for PLL and timing setup.
- Connector-private DP state supplies `dp_clock`, `dp_lane_count`, DPCD, bridge IDs, HPD IDs, eDP state, and IGP lane information for DIG command construction.
- External DP bridge encoders are represented as DRM encoders but controlled by the primary encoder through `atombios_external_encoder_setup()`.
- Audio setup is integrated through `radeon_audio_dpms()` and `radeon_audio_mode_set()` whenever HDMI or DP modes are selected and audio is enabled.
- Backlight state integrates with Linux backlight core and AtomBIOS scratch registers so firmware and driver agree on brightness level.

## Risks

- DIG routing differs significantly across DCE3, DCE3.2, DCE4, DCE4.1, DCE5, DCE6, and DCE8. A wrong frontend, link, PHY, HPD, or PLL-source field can leave a display dark.
- AtomBIOS table revision handling is dense. Several unions write different layouts for the same logical command, so revision mistakes can corrupt command parameters.
- DPMS order is hardware-sensitive, especially for eDP power, DP sink D3, DP video on/off, transmitter enable, external bridge actions, and backlight sequencing.
- Backlight registration has platform and ACPI policy guards. Registering when another backlight provider owns brightness can create conflicting controls.
- `atombios_get_encoder_mode()` depends on connector state and audio policy; stale connector routing can make the driver program HDMI, DVI, CRT, or DP incorrectly.
- Some detect paths depend on AtomBIOS scratch registers after load-detection commands, which can be fragile across firmware versions.

## Test/Build Signals

- Build signal: this file exercises many AtomBIOS parameter definitions and DRM helper signatures, so compile errors usually expose command-struct or callback API drift.
- Encoder-registration signal: the expected number and type of DRM encoders should appear after AtomBIOS object enumeration, and duplicate encoder enums should merge device masks rather than allocate duplicates.
- Modeset signal: DPMS, prepare, mode_set, commit, and disable should run without `Unknown table version`, `chosen encoder in use`, or incorrect encoder-index diagnostics.
- Display signal: HDMI/DVI/LVDS/DP/analog outputs should light with correct routing, color depth, audio behavior, and backlight state.
- Detection signal: DAC and external bridge load-detect paths should update scratch bits that map to connected/disconnected connector status.
