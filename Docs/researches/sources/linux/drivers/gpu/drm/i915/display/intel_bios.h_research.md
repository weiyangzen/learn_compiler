# Research: sources/linux/drivers/gpu/drm/i915/display/intel_bios.h

## Purpose

`intel_bios.h` declares the i915 display subsystem interface for parsed Video BIOS Table data. It keeps VBT internals private while exposing initialization, cleanup, panel parsing, encoder capability queries, and port/pin/link helper APIs.

## Important APIs and Data Structures

- `enum intel_backlight_type` describes VBT backlight control methods such as PMIC, LPSS, display DDI, DSI DCS, panel driver interface, and VESA eDP AUX interface.
- Lifecycle functions: `intel_bios_init()`, `intel_bios_init_panel_early()`, `intel_bios_init_panel_late()`, `intel_bios_fini_panel()`, and `intel_bios_driver_remove()`.
- Validation and presence queries: `intel_bios_is_valid_vbt()`, `intel_bios_is_tv_present()`, `intel_bios_is_lvds_present()`, `intel_bios_is_port_present()`, and `intel_bios_is_dsi_present()`.
- Encoder data access: `intel_bios_encoder_data_lookup()` and `intel_bios_for_each_encoder()`.
- Encoder capability helpers report DVI, HDMI, DP, eDP, DSI, DP dual-mode, Type-C USB, TBT, LSPCON, dedicated external, dynamic TC allocation, lane reversal, HPD inversion, and mapped port.
- Link and signal helpers expose AUX channel, shared AUX status, DP boost level, DP max lane count/link rate, eDP rejected rates, HDMI boost/DDC/level-shift/max TMDS clock, and DSC params.
- `intel_bios_debugfs_register()` installs the VBT debugfs file.

## Control Flow

Callers initialize display-wide VBT state with `intel_bios_init()`, then use encoder data queries during output setup. Panel code runs early initialization before EDID is available and late initialization with EDID fallback support, then releases panel-specific allocations with `intel_bios_fini_panel()`. Driver teardown calls `intel_bios_driver_remove()` to release parsed display-device and BDB block lists.

## Dependencies

The header includes `<linux/types.h>` and forward-declares DRM/i915 structures plus `enum aux_ch` and `enum port`. It deliberately points users to `intel_vbt_defs.h` only for private VBT data and asks them to consume cleaned parsed data through `struct intel_vbt_data` within `struct intel_display`.

## Integration Points

This header is used by display initialization, connector/panel setup, DP/HDMI/DSI encoder setup, backlight code, DSC configuration, AUX/DDC setup, and debugfs registration. It is the main internal contract between firmware parsing and the rest of i915 display.

## Risks

Most functions return defaults when VBT data is absent or version-gated. Callers must handle zero, false, `PORT_NONE`, `AUX_CH_NONE`, and `NULL` without treating them as fatal unless required for that output. The opaque `struct intel_bios_encoder_data` prevents direct field access outside the parser, so adding new VBT consumers should generally add accessor helpers rather than exposing private layouts.

## Test and Build Signals

Build signals include all users compiling without private VBT structure definitions. Runtime validation is through successful VBT initialization, connector discovery matching firmware, panel init with correct fixed modes/backlight data, and debugfs registration/readout.
