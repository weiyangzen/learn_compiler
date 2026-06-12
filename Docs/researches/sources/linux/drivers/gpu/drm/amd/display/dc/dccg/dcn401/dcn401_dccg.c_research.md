# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dccg/dcn401/dcn401_dccg.c

## Purpose
This file implements the DCN 4.01 DCCG backend. It keeps DPP, DP stream, SYMCLK, PHY symbol, DSC, and pixel-divider control, but it replaces older DTB DTO setup with a DP DTO path for non-TMDS signals and exposes nulls for unsupported legacy DTB/audio DTO hooks.

## Important APIs and Data Structures
- `dccg401_create()` installs `dccg401_funcs`.
- `dccg401_update_dpp_dto()` programs DPP DTO phase/modulo and controls `DPPCLK#_EN`.
- `dccg401_set_dp_dto()` programs DP DTO integer, phase, modulo, DTBCLK_P source, and pipe DTO source for non-TMDS signals.
- `dccg401_get_pixel_rate_div()` and `dccg401_set_pixel_rate_div()` map TMDS pixel-rate divider enum values to one-bit per-OTG fields and expose DP DTO integer readback.
- `dccg401_enable/disable_symclk32_le()`, `dccg401_enable/disable_symclk_se()`, and `dccg401_set_physymclk()` handle symbol-clock routing and root gating.
- `dccg401_set_dto_dscclk()` and `dccg401_set_ref_dscclk()` switch DSC clocks between DTO and refclk.

## Control Flow
Initialization disables SYMCLK32 SE through DCN 3.1 helpers, disables four SYMCLK32 LE instances, disables four DP stream clocks, and releases PHY symbol clocks when root clock optimization requests it. DP stream clock selection either disables the selected HPO instance when source is `REFCLK` or enables it from the OTG-selected source. Non-TMDS DP DTO setup validates `refclk_hz`, computes integer and fractional DTO components, ungates related DTB/SYMCLK32 roots, selects DTBCLK_P source, writes phase/modulo and integer fields, and toggles `DP_DTO_ENABLE` plus `PIPE_DTO_SRC_SEL`.

## Dependencies
The implementation includes `dcn401_dccg.h`, `dcn31/dcn31_dccg.h`, and `dcn20/dcn20_dccg.h`. It depends on `dc_is_tmds_signal()`, `struct dp_dto_params`, `struct dtbclk_dto_params` for source selection, `enum pixel_rate_div`, `enum streamclk_source`, and DCN 3.1 diagnostic/register-state helpers.

## Integration Points
`dccg401_funcs` is consumed through the generic display DCCG interface. Several older hooks are intentionally `NULL`: `set_dtbclk_dto`, `set_valid_pixel_rate`, and `set_audio_dtbclk_dto`. Later DCN 4.2 code reuses many DCN 4.01 functions directly, including DP stream clock control, DP DTO programming, pixel-rate readback, SYMCLK32 LE controls, DSC clock selection, and DTBCLK_P source selection.

## Risks
Callers must respect the null function-table hooks or guard before invoking them. `dccg401_set_dp_dto()` only programs DP DTOs for non-TMDS signals; TMDS flows rely on pixel-rate divider setup. DTO integer/phase values are written into fields whose widths must match hardware expectations. The code enables gate-disable bits for related clocks during DP DTO programming, so sequencing mistakes can leave roots forced ungated. SYMCLKE support is guarded by a mask check in some paths but not all related field tables.

## Test and Build Signals
Build signals include successful DCN 4.01 register-field expansion and no unresolved references to null hooks. Runtime signals include correct non-TMDS DP pixel clock generation, TMDS divider readback of divide-by-2 or divide-by-4, no dentist wait timeout after divider writes, stable DP stream enable/disable, and DSC clock transitions between DTO and refclk.
