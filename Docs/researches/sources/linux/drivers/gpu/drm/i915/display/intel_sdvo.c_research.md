# Research: sources/linux/drivers/gpu/drm/i915/display/intel_sdvo.c

## Purpose

`intel_sdvo.c` implements the i915 display driver support for Serial Digital Video Output encoders on older Intel platforms. It handles SDVO command transport over I2C, encoder and connector discovery, mode validation and programming, TV/LVDS/HDMI/DVI-specific properties, hotplug, EDID/DDC access, audio/AVI infoframes, and the SDVO port register enable/disable sequence.

## Important APIs/data structures

- `struct intel_sdvo` wraps `struct intel_encoder` and stores the SDVO I2C adapter, target address, DDC proxy adapters, `sdvo_reg`, device capabilities, colorimetry capability, clock limits, hotplug bits, and cached SDVO DTD flags.
- `struct intel_sdvo_connector` wraps `struct intel_connector` and tracks the SDVO output flag, TV format/property objects, scan/position limits, enhancement properties, brightness, and whether the connector is treated as HDMI.
- `struct intel_sdvo_connector_state` extends the digital connector state with TV overscan, position, sharpness, filters, and dot-crawl values.
- Exported entry points are `intel_sdvo_port_enabled()` and `intel_sdvo_init()`, with the rest of the file built as the private implementation behind the encoder/connector callbacks.
- The SDVO command helpers include `intel_sdvo_write_cmd()`, `intel_sdvo_read_response()`, `intel_sdvo_get_value()`, `intel_sdvo_set_value()`, target input/output selection, active output control, timing get/set, clock multiplier control, and command debug/status decoding.
- Mode and timing conversion is centered on `struct intel_sdvo_dtd`, `intel_sdvo_get_dtd_from_mode()`, and `intel_sdvo_get_mode_from_dtd()`.

## Control flow

Initialization begins in `intel_sdvo_init()`: it validates the port, allocates the encoder object, obtains the proper GMBUS/I2C access, probes target addresses, fetches capabilities, checks advertised outputs, initializes DDC proxy adapters, creates connectors, sets connector helpers/properties, and wires the encoder hooks. Output initialization filters the device output flags and creates SDVO connector instances for TMDS, RGB, LVDS, and TV-style outputs.

Detection runs through `intel_sdvo_detect()`. It checks display driver access, selects the target output, queries attached displays, and then uses output-type-specific handling: TMDS relies on EDID digital matching, other outputs can match EDID class or assume connected when the SDVO device reports attachment but EDID is absent.

Modesetting runs through `intel_sdvo_compute_config()`, `intel_sdvo_pre_enable()`, `intel_enable_sdvo()`, and disable/post-disable hooks. Compute forces RGB 8 bpc, derives TV/LVDS preferred input timing where needed, sets pixel multipliers, determines HDMI/audio/limited-range state, adjusts TV clocking, and builds AVI infoframes. Pre-enable writes properties, input/output maps, output and input DTDs, HDMI/DVI encoding, TV format, pixel replication, clock multiplier, and the SDVO port control register. Enable asserts `SDVO_ENABLE`, waits for vblanks, checks input training, and activates the target output. Disable clears active outputs and the port enable bit, including the IBX pipe-A workaround.

Runtime state readout uses `intel_sdvo_get_hw_state()`, `intel_sdvo_port_enabled()`, and `intel_sdvo_get_config()` to reconstruct active outputs, pipe selection, sync flags, pixel multiplier, colorimetry, audio, HDMI encoding, AVI infoframe, and ELD state.

## Dependencies

This file depends heavily on DRM core connector/encoder helpers, i915 display state types, GMBUS/I2C helpers, register access helpers, display register definitions, panel helpers, audio helpers, EDID helpers, hotplug helpers, and SDVO protocol definitions from `intel_sdvo_regs.h`. It also relies on platform predicates such as `HAS_PCH_SPLIT()`, `HAS_PCH_CPT()`, `HAS_HOTPLUG()`, and display-version/platform feature flags.

## Integration points

- Encoder integration is through `intel_encoder` callbacks for compute config, pre-enable, enable, audio enable/disable, disable/post-disable, hardware state readout, and destruction.
- Connector integration is through `drm_connector_funcs` and `drm_connector_helper_funcs`, including detect, mode enumeration, property get/set, duplicate state, and atomic check.
- DDC integration uses per-output proxy I2C adapters that switch the SDVO control bus before forwarding transfers.
- HDMI integration programs SDVO HDMI encode mode, colorimetry, pixel replication, AVI infoframes, ELD, and audio status over the SDVO command protocol.
- TV/LVDS integration attaches legacy TV format/enhancement properties and panel fixed-mode handling.

## Risks

- SDVO devices are often non-compliant; many helpers treat command failures as recoverable or produce unknown/disconnected status, so regressions can appear only on rare hardware.
- The command protocol is byte-order and structure-size sensitive; packed structures and `BUILD_BUG_ON()` size checks are important.
- Pre-enable performs some hardware programming during compute/config-like paths for TV/LVDS preferred timings, which can surprise atomic sequencing assumptions.
- Pixel multiplier handling differs across older platforms, DPLL generations, and SDVO device state; mismatches are warned but can still cause bad clocks.
- Shared DDC and Mac mini fallback behavior can misclassify analog versus digital monitors if EDID matching changes.
- Many properties are optional and are created only when device capabilities report support, so property state code must tolerate missing property pointers.

## Test/build signals

Build coverage should compile this file with `I915` enabled and exercise the packed SDVO structures, callback signatures, and platform conditionals. Runtime signals include DRM KMS debug logs for command failures, capability dumps, pixel multiplier mismatch warnings, hotplug enable warnings, DTD read failures, and mode validation failures. Useful integration tests are boot/probe on SDVO-era hardware, connector detection with DVI/VGA/TV/LVDS devices, mode setting with 1x/2x/4x pixel multipliers, HDMI audio/infoframe validation, TV property atomic changes, and suspend/resume or hotplug cycling.
