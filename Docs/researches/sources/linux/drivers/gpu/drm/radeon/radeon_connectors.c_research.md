# Research: sources/linux/drivers/gpu/drm/radeon/radeon_connectors.c

## Purpose
This file provides Radeon DRM connector objects, detection logic, mode enumeration, connector properties, and hotplug handling. It covers legacy and ATOM-era VGA, DVI, HDMI, TV, LVDS, eDP, DisplayPort, and DP bridge connectors, mapping physical connector behavior into DRM connector helper callbacks.

## Important APIs/Data Structures
- `radeon_add_atom_connector()` and `radeon_add_legacy_connector()` allocate `struct radeon_connector`, initialize DRM connector functions, attach properties, wire DDC/AUX buses, and register connectors.
- `radeon_connector_hotplug()` handles HPD events and retrains native DisplayPort links when needed.
- `radeon_connector_get_edid()`, `radeon_connector_free_edid()`, and `radeon_ddc_get_modes()` manage EDID acquisition from AUX, I2C, switcheroo DDC, or BIOS fallback.
- Detection callbacks include `radeon_lvds_detect()`, `radeon_vga_detect()`, `radeon_tv_detect()`, `radeon_dvi_detect()`, and `radeon_dp_detect()`.
- Mode callbacks include `radeon_lvds_get_modes()`, `radeon_vga_get_modes()`, `radeon_tv_get_modes()`, `radeon_dp_get_modes()`, and mode validators for LVDS, VGA, TV, DVI, and DP.
- `radeon_connector_set_property()` and `radeon_lvds_set_property()` handle coherent mode, audio, dithering, underscan, TV standard, load detect, TMDS PLL source, scaling mode, and output CSC properties.
- Key structures include `struct drm_connector`, `struct radeon_connector`, `struct radeon_connector_atom_dig`, `struct radeon_encoder`, `struct radeon_i2c_chan`, `struct radeon_hpd`, and `struct radeon_router`.

## Control Flow
Connector creation first rejects unknown or disabled TV outputs, merges duplicate connector IDs, detects shared DDC lines, and detects DP bridge encoders. It then initializes connector function tables based on connector type, attaches type-specific DRM properties, assigns polling or HPD behavior, registers the connector, and initializes DP AUX when available.

Detection usually acquires runtime PM outside poll-worker context, performs HPD/DDC/load-detect checks in connector-specific order, updates `radeon_connector->use_digital` for dual-mode connectors, resolves shared analog encoder conflicts, updates BIOS scratch registers through ATOM or COMBIOS helpers, optionally runs HDMI/DP audio detection, and releases runtime PM. DVI detection is the most complex path because it must distinguish analog from digital sinks, handle shared DDC, broken EDIDs, HPD-before-DDC timing, and destructive load detection only when forced.

Mode enumeration fetches EDID, updates the DRM EDID property, adds EDID modes, records native modes, and for panels adds BIOS/native fallback modes plus scaled common modes. DP/eDP paths power panels or configure bridge DDC as needed, while mode validation enforces panel bounds, scaling restrictions, DVI/HDMI clock limits, DP bandwidth checks, and device maximum pixel clock.

## Dependencies
This file depends on DRM connector, CRTC helper, EDID, probe helper, and DP AUX/MST helper APIs; Radeon HPD, DP, I2C, audio, router, ATOM, and COMBIOS helpers; Linux runtime PM; and VGA switcheroo DDC handling. It shares connector state with Radeon encoders and mode configuration properties stored under `rdev->mode_info`.

## Integration Points
It is the connector-facing integration layer for Radeon KMS. COMBIOS and ATOM BIOS parsers call the add-connector APIs after discovering topology. Encoder helpers call back through `best_encoder` choices selected here. Hotplug work, audio detection, DP link training, EDID property updates, scaling and CSC changes, and firmware scratch-register updates all pass through this file.

## Risks
Shared DDC and hybrid analog/digital connectors can misidentify the active port if HPD, DDC, or load detect disagree. Some detection paths intentionally avoid destructive polling unless forced, so stale status is possible when relying on prior load detection. Runtime-PM handling must remain balanced across early exits. Hardcoded EDID fallback is disabled for PX runtime-PM cases to avoid false connected status. DP/eDP paths depend on panel power sequencing and DPCD availability; retraining without valid DPCD is intentionally skipped.

## Test/Build Signals
Build signals include DRM connector helper, DP AUX, runtime PM, VGA switcheroo, Radeon audio, and ATOM/COMBIOS helper availability. Runtime signals include correct connector registration and polling flags, valid EDID property updates, stable hotplug and DP retraining, accurate analog-vs-digital DVI selection, expected audio detection on digital connectors, correct scaling/underscan property modesets, and balanced runtime-PM behavior during forced and non-forced detection.
