# Research: sources/linux/drivers/gpu/drm/radeon/radeon_encoders.c

## Purpose
`radeon_encoders.c` provides shared encoder/connector policy helpers for Radeon display setup. It decides clone masks, maps BIOS-supported device bits to encoder enum IDs, links encoders to connectors, registers panel backlight control, finds active or initialization connectors, identifies external DP bridge encoders, fixes panel modes to native timings, determines dual-link digital requirements, and classifies digital encoders.

## Important APIs and Data Structures
- `radeon_setup_encoder_clones()` computes `possible_clones` for each DRM encoder using `radeon_encoder_clones()`.
- `radeon_get_encoder_enum()` maps ATOM device support bits and DAC IDs to encoder object enum IDs.
- `radeon_link_encoder_connector()` attaches encoders to matching connectors based on Radeon device bitmasks.
- `radeon_encoder_set_active_device()`, `radeon_get_connector_for_encoder()`, and `radeon_get_connector_for_encoder_init()` maintain and query the active connector relation.
- `radeon_get_external_encoder()` and `radeon_encoder_get_dp_bridge_encoder_id()` support external bridge chips such as Travis and Nutmeg.
- `radeon_panel_mode_fixup()` and `radeon_dig_monitor_is_duallink()` implement panel timing and link-width decisions.

## Control Flow
Display setup calls clone setup after connector discovery and later links encoders to connectors by intersecting `radeon_encoder->devices` with `radeon_connector->devices`. LCD-capable encoders trigger backlight setup. Backlight selection uses module policy plus hardware quirks: explicit disable/enable wins, auto mode disables native control for selected old hardware and one known laptop, otherwise uses AtomBIOS or legacy backlight initialization, falling back to ACPI video registration if no native backlight appears.

Connector queries iterate DRM mode-config lists. Dual-link checks find the active or initial connector, inspect connector type, digital/analog DVI state, DP sink type, HDMI capability, ASIC generation, and pixel clock thresholds. Panel fixup copies native mode timing and CRTC timing fields into the adjusted mode, with AVIVO-specific display-size handling.

## Dependencies
The file depends on DRM device/EDID types, ACPI video backlight registration, Radeon AtomBIOS and legacy encoder helpers, connector/encoder private structs from `radeon.h`, ASIC generation macros, and ATOM device/encoder object IDs from AtomBIOS headers.

## Integration Points
`radeon_display.c` calls `radeon_setup_encoder_clones()` during connector setup and uses `radeon_get_connector_for_encoder()` during scaling fixups. AtomBIOS and legacy display initialization code call these helpers while constructing encoders/connectors. Backlight integration updates `rdev->mode_info.bl_encoder`, later used by resume and power-management code.

## Risks
Encoder-device bitmask mismatches can attach wrong encoders or omit valid paths. Clone restrictions are conservative for R600+, LVDS/TV, and DFP2; loosening them can expose PLL/routing conflicts. `radeon_dig_monitor_is_duallink()` assumes a connector is found and then dereferences Radeon connector private data, so invalid encoder/connector relationships can crash. Backlight auto policy includes platform quirks and architecture conditionals; regressions can remove brightness control or create duplicate native/ACPI controls.

## Test and Build Signals
Build should cover `CONFIG_PPC_PMAC` and ACPI video availability. Runtime signals include correct connector-to-encoder attachments in display setup logs, working brightness control on LCD/eDP panels, valid clone masks for legacy dual-output hardware, correct single-link/dual-link behavior for high-clock DVI/HDMI modes, and stable native panel timing after mode fixups.
