# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_link_encoder.h

## Purpose
`dce_link_encoder.h` is the DCE link encoder hardware contract. It defines register-list macros for AUX, HPD, DIG, DP, DMCU, DAC, and generation-specific link encoder blocks, stores those register offsets in DCE-specific structs, and declares the public DCE link encoder operations implemented by `dce_link_encoder.c`.

## Important APIs/Data Structures
- `TO_DCE110_LINK_ENC()` converts `struct link_encoder *` to `struct dce110_link_encoder *`.
- Register-list macros include `AUX_REG_LIST()`, `HPD_REG_LIST()`, `LE_COMMON_REG_LIST_BASE()`, `LE_COMMON_REG_LIST()`, SI-only `LE_DCE60_REG_LIST()`, and DCE80/DCE100/DCE110/DCE120 variants.
- `struct dce110_link_enc_aux_registers` stores AUX control and DPHY RX control offsets.
- `struct dce110_link_enc_hpd_registers` stores HPD control offset.
- `struct dce110_link_enc_registers` stores DMCU, DIG backend, DP, DP MST, DP secondary packet, DPHY pattern, and DAC register offsets.
- `struct dce110_link_encoder` embeds the generic `struct link_encoder` plus pointers to link, AUX, and HPD register tables.
- Declared operations cover construction, validation, hardware init, output setup/enable/disable, DP lane/pattern programming, MST SAT update, DIG BE/FE connection, HPD, PSR, and max link capability reporting.

## Control Flow
The header establishes the object model used by the implementation. A caller passes generation-appropriate register tables into `dce110_link_encoder_construct()` or SI-only `dce60_link_encoder_construct()`. The resulting object is driven through the embedded `link_encoder` callback table. Validation and setup happen before enable; DP-specific link training calls lane and pattern programming; disable unwinds PHY state; destroy releases HPD GPIO and the DCE wrapper.

## Dependencies
- Includes `link_encoder.h` for the generic interface and shared display link types.
- Register macros rely on `SR`, `SRI`, and generated `mm` register symbols supplied by DCE headers included by resource files.
- Function prototypes depend on display core types such as `encoder_init_data`, `encoder_feature_support`, `dc_crtc_timing`, `dc_stream_state`, `dc_link_settings`, `dc_lane_settings`, `encoder_set_dp_phy_pattern_param`, and `link_mst_stream_allocation_table`.
- SI-only constructor and register list depend on `CONFIG_DRM_AMD_DC_SI`.

## Integration Points
- This header is included by the DCE link encoder implementation and by resource construction code that builds per-ASIC register tables.
- `struct dce110_link_encoder` is the bridge between generic link management and DCE-specific register programming.
- AUX/HPD register pointers can be `NULL`, which selects no-HPD behavior in the implementation.
- DP MST, PSR, and HPD callbacks declared here are consumed by upper display link management through `struct link_encoder_funcs`.

## Risks
- Register-list variants differ subtly: DCE120 omits `DP_DPHY_INTERNAL_CTRL`, DCE80/DCE100 include `DAC_ENABLE`, and DCE60 lacks newer scrambler-related registers. Wrong table selection can produce invalid register writes.
- The visible prototype area contains a duplicated stray line after `dce110_link_encoder_validate_dp_output()` (`const struct dc_crtc_timing *crtc_timing);`), which is a header parse/build risk in this snapshot.
- The file declares `dce110_get_dig_frontend()` but the main operation table returns it through the generic callback; callers must treat the returned value as an engine ID despite the `unsigned int` return type.
- Register structs include fields not present in every generation, so implementation must check register offsets where optional hardware exists.

## Test/Build Signals
- Header compilation through both regular and SI-enabled builds is the primary signal.
- Resource table initializers that use `LE_*_REG_LIST()` validate that every expected field exists.
- Link encoder callback users provide runtime coverage through mode validation, link training, HPD handling, MST allocation, and PSR setup.
