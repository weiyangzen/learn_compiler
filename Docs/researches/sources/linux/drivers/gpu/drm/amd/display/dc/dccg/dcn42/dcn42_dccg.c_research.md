# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dccg/dcn42/dcn42_dccg.c

## Purpose
This file implements the DCN 4.2 DCCG variant. It mostly composes DCN 3.5 and DCN 4.01 behavior while overriding OTG add/drop pixel controls, global fine-grain clock gating, PHY symbol clock gating semantics, TMDS pixel-rate divider writes, FIFO resync, initialization, and object construction.

## Important APIs and Data Structures
- `dccg42_create()` allocates a `struct dcn_dccg` with `kzalloc()` and installs `dccg42_funcs`.
- `dccg42_otg_add_pixel()` and `dccg42_otg_drop_pixel()` program the separate `OTG_ADD_DROP_PIXEL_CNTL` register rather than per-OTG pixel-rate control fields.
- `dccg42_enable_global_fgcg()` honors `dc->debug.disable_clock_gate` before programming `DCCG_GLOBAL_FGCG_REP_DIS`.
- `dccg42_set_physymclk()` programs PHY A-E symbol clock source and root-gate fields with DCN 4.2-specific gate-disable behavior.
- `dccg42_set_pixel_rate_div()` writes TMDS divider fields without the DCN 4.01 dentist wait.
- `dccg42_trigger_dio_fifo_resync()` pulses `RESYNC_FIFO_LEVEL_ADJUST_EN` and waits for `DISPCLK_FREQ_RAMP_DONE`.

## Control Flow
Initialization disables HPO SE SYMCLK32 via DCN 3.5, disables four LE instances and DP stream clocks via DCN 4.01 helpers when root-clock optimization bits request it, and forces all PHY symbol root gates disabled when PHY symbol root optimization is not enabled. The function table maps many operations to inherited helpers: DPP and DSC from DCN 3.5, DP DTO and stream clock from DCN 4.01, SYMCLK SE from DCN 3.5, and register-state readback from DCN 3.1.

## Dependencies
The file includes `dcn35/dcn35_dccg.h` and `dcn42_dccg.h`, which itself includes DCN 4.01 declarations. It depends on DCN 3.1, 3.5, and 4.01 functions being link-visible, plus register fields defined by the DCN 4.2 mask list.

## Integration Points
`dccg42_funcs` is the integration surface for DCN 4.2 display resources. It intentionally leaves `set_dtbclk_dto`, `set_valid_pixel_rate`, and `set_audio_dtbclk_dto` as `NULL`, following the DCN 4.01 DP DTO model. It adds the `dccg_enable_global_fgcg` hook to expose global FGC control.

## Risks
The function table mixes helpers from several generations, so semantic differences in gate-disable polarity and instance count matter. `dccg42_set_pixel_rate_div()` omits the dentist wait used by DCN 4.01, which may be intentional for new hardware but is a behavioral change. `dccg42_set_physymclk()` writes PHYE fields, so the register table must include those fields for all consumers. Null hooks require caller discipline.

## Test and Build Signals
Build signals include successful linkage against DCN 3.5 and 4.01 helpers and generated DCN 4.2 fields such as `OTG_ADD_DROP_PIXEL_CNTL` and `RESYNC_FIFO_LEVEL_ADJUST_EN`. Runtime signals include successful OTG add/drop operations, FIFO resync completion through `DISPCLK_FREQ_RAMP_DONE`, correct global FGC disable when debug disables clock gating, and stable DP DTO/stream paths inherited from DCN 4.01.
