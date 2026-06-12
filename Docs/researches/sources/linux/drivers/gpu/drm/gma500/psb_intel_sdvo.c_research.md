# Research: sources/linux/drivers/gpu/drm/gma500/psb_intel_sdvo.c

## Purpose

This file implements the gma500 SDVO encoder and connector support. It discovers SDVO devices on SDVOB/SDVOC, communicates with the SDVO chip over I2C command registers, creates DRM connectors for digital, analog, TV, and LVDS outputs, manages mode timing conversion, DPMS, output properties, DDC proxying, and save/restore state.

## Important APIs/Data Structures

- `struct psb_intel_sdvo` extends `struct gma_encoder` with the SDVO I2C adapter, target address, DDC proxy adapter, port register, output flags, capabilities, pixel clock limits, HDMI/TV/LVDS state, TV format, input DTD, and saved register value.
- `struct psb_intel_sdvo_connector` extends `struct gma_connector` with output type, audio override, TV/enhancement properties, margins, and current/max values for SDVO enhancement controls.
- Command helpers `psb_intel_sdvo_write_cmd()`, `psb_intel_sdvo_read_response()`, `psb_intel_sdvo_get_value()`, and `psb_intel_sdvo_set_value()` implement the SDVO I2C command protocol.
- Timing helpers convert between DRM modes and SDVO DTDs: `psb_intel_sdvo_get_dtd_from_mode()` and `psb_intel_sdvo_get_mode_from_dtd()`.
- DRM integration is provided by encoder helper funcs, connector funcs, and connector helper funcs wired to DPMS, mode fixup, mode set, detection, mode enumeration, and property setting.

## Control Flow

- Initialization enters `psb_intel_sdvo_init()`. It allocates the encoder, chooses the SDVO target address and I2C bus, creates a DDC proxy adapter, initializes the DRM encoder, probes SDVO I2C registers, enables hotplug support, reads device capabilities, creates connectors based on output flags, selects the DDC bus, targets input 0, and reads the input pixel clock range.
- Detection uses `SDVO_CMD_GET_ATTACHED_DISPLAYS`, optional TV delay, EDID probing through the SDVO DDC proxy or analog fallback, and output-flag matching to return connected, disconnected, or unknown. Successful detection updates `attached_output`, HDMI audio state, TV clock needs, and LVDS status.
- Mode validation rejects doublescan, out-of-range clocks, and LVDS modes larger than the fixed panel mode. Mode fixup may preprogram output timings for TV/LVDS, create preferred input timings, and apply the SDVO pixel multiplier to the adjusted mode.
- Mode set maps SDVO inputs to outputs, programs output and input DTDs, configures DVI/HDMI encode and TV format, sets clock multiplier, then updates the SDVOB/SDVOC register with pipe, border, audio, stall, and preserve-mask bits.
- DPMS disables active outputs and the SDVO port for off modes; for on, it enables the port, waits for vblank, checks trained inputs, and reactivates attached outputs.
- Property changes update DRM object state, map TV/LVDS enhancement properties to SDVO set commands, and trigger a CRTC mode reset when an active encoder needs reprogramming.

## Dependencies

This file depends on Linux I2C, delay, allocation, DRM CRTC/helper/EDID APIs, and gma500 internals from `psb_drv.h`, `psb_intel_drv.h`, `psb_intel_reg.h`, and `psb_intel_sdvo_regs.h`. It relies on GMBUS adapters, VBT SDVO mappings, gma connector/encoder helpers, register access macros, and the DRM mode/property model.

## Integration Points

- Called by the gma500 device setup code to initialize SDVO ports.
- Uses `drm_get_edid()`, `drm_add_edid_modes()`, and connector EDID properties for monitor discovery.
- Exposes DRM connectors and properties for userspace mode setting, force-audio/broadcast RGB hooks, TV margins, TV format, and enhancement controls.
- Coordinates with CRTC helpers through `gma_encoder_prepare`, `gma_encoder_commit`, `gma_best_encoder`, and `drm_crtc_helper_set_mode()`.
- Integrates with hotplug by setting `dev_priv->hotplug_supported_mask` for SDVOB/SDVOC.

## Risks

- The SDVO command protocol is timing-sensitive and uses small packed responses; wrong sizes, target selection, or DDC bus switching can produce failed detection or bad mode programming.
- `psb_intel_sdvo_write_sdvox()` intentionally writes both SDVO registers twice for hardware quirks; simplifying this path risks regressions on affected systems.
- HDMI support is partial: `psb_intel_sdvo_set_avi_infoframe()` reports unsupported and returns false, so HDMI behavior may be limited even when a sink is detected.
- TV and LVDS mode fixup preprograms output timings earlier than ideal, which can surprise changes that assume fixup is side-effect free.
- Property handling mirrors left/right and top/bottom margins and reprograms active CRTCs; invalid max/current state can cause user-visible mode reset failures.

## Test/Build Signals

- Build signal: successful compilation requires matching SDVO command structs, DRM helper APIs, and gma500 private structs.
- Probe signal: debug output should show SDVO VID/DID, clock range, input availability, and no "No SDVO device found" messages for present hardware.
- Runtime signal: EDID reads through the proxy adapter, connector status transitions, mode lists, DPMS on/off, TV property updates, and LVDS fixed-mode handling exercise the main paths.
- Failure signal: I2C transfer errors, `SDVO_CMD_STATUS_*` failures, missing DDC modes, or repeated sync-training warnings indicate SDVO transport or timing issues.
