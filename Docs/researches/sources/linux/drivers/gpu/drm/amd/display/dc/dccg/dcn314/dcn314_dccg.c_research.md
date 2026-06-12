# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dccg/dcn314/dcn314_dccg.c

## Purpose
This file implements the DCN 3.14 DCCG variant. It layers pixel-rate divider control, DTBCLK_P source selection, DP stream clock muxing by HPO instance, valid-pixel-rate programming, DIO FIFO resync, and DPP root clock control on top of reusable DCN 3.1 behavior.

## Important APIs and Data Structures
- `dccg314_create()` installs `dccg314_funcs` into a new `struct dcn_dccg`.
- `dccg314_set_dtbclk_dto()` programs a DTB DTO at one quarter of pixel clock and then selects DTO source `2`.
- `dccg314_set_dpstreamclk()` routes each DP HPO stream clock from an OTG-selected DTBCLK_P source.
- `dccg314_set_pixel_rate_div()` and `dccg314_get_pixel_rate_div()` manage K1/K2 fields in `OTG_PIXEL_RATE_DIV`.
- `dccg314_dpp_root_clock_control()` gates DPP clocks through DTO phase/modulo conventions.
- `dccg314_trigger_dio_fifo_resync()` copies dentist read divider to write divider to resynchronize FIFO timing.

## Control Flow
Initialization loops across four OTG/HPO instances and two LE instances, calling DCN 3.1 disable helpers where possible. DP stream setup first sets `DTBCLK_P_CNTL` for the OTG and then enables or disables the requested `DPSTREAMCLK#` with source selection. DTB DTO programming writes modulo and phase, enables the DTO, waits for enable status, sets pixel rate dividers to 1:1, and finally selects pipe DTO source. DPP root clock control skips if state already differs from the requested transition; otherwise it enables full-rate DTO values when ungating or zero-Hz DTO values when gating.

## Dependencies
The implementation depends on DCN 3.1 functions from `dcn31/dcn31_dccg.h`, DCN 2.x compatibility helpers, register macros from `reg_helper.h`, and common display core types. It uses `struct dtbclk_dto_params`, `enum streamclk_source`, `enum pixel_rate_div`, and the `dpp_clock_gated` state in `struct dccg`.

## Integration Points
The `dccg314_funcs` table reuses many DCN 3.1 handlers while overriding DTB DTO, DP stream clock routing, pixel rate dividers, DPP root clock control, FIFO resync, valid-pixel-rate setup, and DTBCLK_P source control. DCN 3.14 resource code must provide `DCCG_REG_LIST_DCN314()` and `DCCG_MASK_SH_LIST_DCN314()` tables from the header.

## Risks
The DTB DTO phase calculation is simplified to `req_dtbclk_khz * 1000`, unlike DCN 3.1's division-based ratio; it relies on modulo being `ref_dtbclk_khz * 1000`. The function writes K1/K2 only if both enums are valid, but invalid caller values only break to debugger and return. `dccg314_trigger_dio_fifo_resync()` does not guard against zero read divider, unlike DCN 3.2 and 3.5. Root clock gating state tracking depends on callers keeping `dccg->dpp_clock_gated[]` coherent.

## Test and Build Signals
Build signals include successful linkage against reused DCN 3.1 symbols and generated DCN 3.14 register fields. Runtime signals include no `REG_WAIT` timeout when enabling DTB DTO, expected DP HPO stream clock routing per `dp_hpo_inst`, valid K1/K2 readback, and no FIFO errors after dentist-divider resync.
